# 请阅读 /home/coder/IndustrialPlanner/.docs/common/仿真运行原理.md

已阅读 [仿真运行原理.md](/home/coder/IndustrialPlanner/.docs/common/仿真运行原理.md)。

我对这份文档的核心理解是：当前仿真模型是“传送带传输模型 v2”，目标是用统一的 `缓存类型 + 配方类型 + Link + 缓存组` 原语，把传送带、管道、分流器、反应池、存储箱、仓库等都纳入同一套 tick 求解框架，不再为物流设备写专用求解路径。一个缓存组对应一个求解图节点；端口连接生成边；每 tick 按“推进 → 建图 → 除环 → 逆向分层求解 → 移动物品 → 二次结算配方”执行。

几个关键约束我会记住：

- `ingredient` 只接收，`product` 只输出，`universal` 两边都参与。
- `share-cap` 表示共享容量上限，典型是传送带入/出槽总容量为 1；`share-all` 表示共享同一份存储视图，典型是仓库/暗管。
- `reserved-item` 配方用于搬运类设备，启动时预定物品，100% 后在二次结算中消耗并产出。
- 求解阶段只操作 shadow 状态，真实缓存写回统一放到移动物品阶段。
- 逆向分层遍历从终点开始，严格传送带/管道可被跨越，锚点节点分层处理，已处理节点会截断后续分支。
- 准入口、反应池输出过滤、仓库取/存货都应通过端口 `acceptRule/count`、缓存组 entry 和 Link 自然表达，避免设备特例。

另外，AGENTS 中提到的 `.claude/rules/阅读文档并执行开发计划.md` 在仓库里不存在；我找到了实际同名文件 [阅读文档并执行开发计划.md](/home/coder/IndustrialPlanner/.claude/agents/阅读文档并执行开发计划.md)，并按它的要求读了最新 Stage1 总览。当前 Stage1 是架构建立阶段；当前唯一 `in-progress` 是 ST1-RQ-052，下一步若继续开发，应从公开 logistics kind、renderer 端口 overlay、logistics apply/cancel/touch 返回行为及测试入手。当前这次只是阅读，没有改代码或文档。

# 
在实现该文件的功能前,首先需要搭建如下架构
1. 仿真的tick运行放在background worker里
每当
1. 通过sim 的 contract action发出仿真启动指令
2. world document snapshot发生变化
此时, 读取world document, 编译出拓扑图，注意这里是未剪枝的原始拓扑
注意，编译拓扑图时各个对象的id要采用确定性算法，保证一个设备没有改变任何属性的情况下，拓扑编译是固定的。
然后将该拓扑图发送到worker
worker在里面逐个tick的运行，并且获取每一个tick的快照并存储，最多积累180个tick的数据
提供一个action 可以获取一个指定号码tick的快照数据，并将其拉回前台。

现在在开发之前，你需要根据上述描述进行一次设计，这个设计不涉及代码
你需要设计编译后的拓扑图的类型和字段，并且你需要分析该规则文档里的步骤，哪些可以在编译期确定
哪些仍然要在每个tick运行时确定。

此外你还需要设计每个tick的快照的格式，包括类型和字段。

上述设计都不真的更改代码，而是请你先直接输出。我要审阅

---

下面是设计稿，不涉及任何代码改动。

**总体边界**

前台 `SimulationHost` 负责监听两类事件：`simulation.actions.start()`、`WorldDocument snapshot` 变化。触发后读取 `WorldDocument + Registry`，编译出“未剪枝原始拓扑”，通过 structured clone 发送给 background worker。

worker 只消费编译结果，不直接读取 editor/document/registry。加载新拓扑后清空旧 tick ring buffer，从 `tickNumber = 0` 重新开始。最多保留最近 180 个 tick 快照；请求不存在的 tick 返回 `not-found + availableRange`。

**确定性 ID**

所有编译产物 ID 不使用随机数或编译时间。建议统一用稳定路径：

```ts
deviceId = `device:${worldEntity.id}`
cacheGroupId = `${deviceId}/cache-group:${groupId}`
slotId = `${cacheGroupId}/slot:${slotId}`
portId = `${deviceId}/port:${portGroupId}.${portId}`
edgeId = `edge:${sourcePortId}->${targetPortId}`
linkId = `link:${sorted(endpointSlotIds).join("<->")}:${linkType}`
topologyId = sha256(canonicalJson(documentTopologyInput + registryVersion))
```

如果一个设备属性未变，设备、端口、缓存组、槽位 ID 都保持不变。边 ID 会随连接对象变化而变化，这是合理的。

**编译拓扑类型**

```ts
interface CompiledSimulationTopology {
  schemaVersion: 1;
  topologyId: string;
  documentKey: string;
  documentHash: string;
  registryHash: string;
  tickRate: { ticksPerSecond: number };
  itemCatalog: Record<string, { id: string; domain: "solid" | "liquid"; tags: string[] }>;
  devices: Record<string, CompiledDevice>;
  cacheGroups: Record<string, CompiledCacheGroup>;
  slots: Record<string, CompiledSlotTemplate>;
  ports: Record<string, CompiledPort>;
  links: Record<string, CompiledCacheLink>;
  physicalConnections: Record<string, CompiledPhysicalConnection>;
  transferEdges: Record<string, CompiledTransferEdge>;
  ordering: {
    deviceOrder: string[];
    cacheGroupOrder: string[];
    portOrder: string[];
    edgeOrder: string[];
  };
  diagnostics: CompileDiagnostic[];
}
```

```ts
interface CompiledDevice {
  id: string;
  sourceEntityId: string | null; // 仓库/协议核心拆分节点可为 null
  definitionId: string;
  position: GridPoint | null;
  rotation: GridRotation | null;
  tags: string[];
  transportClass: "strict-belt" | "strict-pipe" | "anchor" | "non-graph";
  cacheGroupIds: string[];
  portIds: string[];
  recipePlan: CompiledRecipePlan | null;
  routing: Record<string, { priorityGroup: number; roundRobinSeed: number }>;
  configHash: string;
}
```

```ts
interface CompiledCacheGroup {
  id: string;
  deviceId: string;
  cacheType: "ingredient" | "product" | "universal";
  slotIds: string[];
  inputPortIds: string[];
  outputPortIds: string[];
  groupOrder: number;
}

interface CompiledSlotTemplate {
  id: string;
  cacheGroupId: string;
  capacity: number;
  domain: "solid" | "liquid" | "any";
  lock: string | null;
  initialItemType: string | null;
  initialCount: number;
  submitMode: "never" | "every-tick" | "every-n-seconds";
  submitIntervalTicks: number | null;
}
```

```ts
interface CompiledPort {
  id: string;
  deviceId: string;
  portGroupId: string;
  portDefinitionId: string;
  kind: "item" | "fluid";
  direction: "input" | "output";
  insideGridPoint: GridPoint;
  outsideGridPoint: GridPoint;
  edge: GridEdge;
  boundCacheGroupIds: string[];
  acceptRule: CompiledAcceptRule;
  count: number | "unlimited";
}
```

```ts
interface CompiledPhysicalConnection {
  id: string;
  sourcePortId: string;
  targetPortId: string;
  sourceOutsideGridPoint: GridPoint;
  targetOutsideGridPoint: GridPoint;
}

interface CompiledTransferEdge {
  id: string;
  physicalConnectionId: string;
  sourcePortId: string;
  targetPortId: string;
  sourceCacheGroupId: string;
  targetCacheGroupId: string;
  acceptRule: CompiledAcceptRule; // source port AND target port
  count: number | "unlimited";
}
```

```ts
interface CompiledCacheLink {
  id: string;
  linkType: "share-cap" | "share-all";
  endpointSlotIds: string[];
  shareLimit: number | null;
}

interface CompiledRecipePlan {
  recipeId: string;
  recipeType: "immediate-consume" | "reserved-item";
  durationTicks: number;
  inputs: Array<{ itemId: string | "same-as-input" | "any"; amount: number }>;
  outputs: Array<{ itemId: string | "same-as-input"; amount: number }>;
  ingredientCacheGroupIds: string[];
  productCacheGroupIds: string[];
}
```

**编译期可以确定**

可以在编译期确定：设备实例、端口世界坐标、端口方向、端口连接、缓存组/槽位结构、初始槽位配置、Link 关系、配方计划、端口 `acceptRule/count` 合并、原始 transfer edge、严格传送带/严格管道/锚点分类、稳定遍历顺序、仓库隐藏节点、协议核心拆分出的虚拟取/存货节点。

也可以预计算静态诊断：缺失 definition、端口无绑定缓存、显然无交集的 acceptRule、explicitLink 指向不存在实体等。但“无交集边”建议保留在 diagnostics，同时不进入 `transferEdges`；这不算运行剪枝，而是静态非法连接。

**每 tick 仍需确定**

每 tick 必须在 worker 内确定：设备进度推进、配方完成/卡 100%、槽位当前 `count/itemType/reservedAmount`、`share-cap` 剩余容量、`share-all` 当前共享视图、`ordered-port-input-capacities`、`ordered-port-output-supplies`、运行图中节点是否有能力、除环结果、逆向分层遍历、入口/出口 shadow 选择、edge count 剩余、实际移动、设备 block、二次结算、routing round-robin 游标前进。

也就是说，前台编译的是“稳定原始拓扑”；worker 每 tick 从它派生“本 tick 求解图”。

**tick 快照格式**

```ts
interface SimulationTickSnapshot {
  schemaVersion: 1;
  topologyId: string;
  documentHash: string;
  tickNumber: number;
  status: "initial" | "running" | "paused" | "stopped";
  slots: Record<string, SlotRuntimeSnapshot>;
  devices: Record<string, DeviceRuntimeSnapshot>;
  nodes: Record<string, NodeSolveSnapshot>;
  transfers: TickTransferSnapshot[];
  routingCursors: Record<string, number>;
  warehouse: Record<string, number>;
  diagnostics: TickDiagnostic[];
}
```

```ts
interface SlotRuntimeSnapshot {
  slotId: string;
  itemType: string | null;
  count: number;
  reserved: Array<{ recipeRunId: string; itemType: string; amount: number }>;
}

interface DeviceRuntimeSnapshot {
  deviceId: string;
  block: boolean;
  recipe: null | {
    runId: string;
    recipeId: string;
    recipeType: "immediate-consume" | "reserved-item";
    progressTicks: number;
    durationTicks: number;
    state: "running" | "waiting-output" | "idle";
  };
}
```

```ts
interface NodeSolveSnapshot {
  cacheGroupId: string;
  result: "solved-run" | "solved-block";
  acceptedInputEdgeIds: string[];
  acceptedOutputEdgeIds: string[];
  blockReason?: string;
}

interface TickTransferSnapshot {
  edgeId: string;
  sourceSlotId: string;
  targetSlotId: string;
  itemType: string;
  amount: number;
}
```

快照只存动态状态；静态信息通过 `topologyId` 回查对应 `CompiledSimulationTopology`。这样 180 tick 的内存压力可控，同时足够支持前台拉取指定 tick、渲染状态、检查 block 与回放物品移动。