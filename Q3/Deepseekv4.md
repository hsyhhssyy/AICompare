# User: 请阅读 /home/coder/IndustrialPlanner/.docs/common/仿真运行原理.md

GitHub Copilot: Read [](file:///home/coder/IndustrialPlanner/.docs/common/%E4%BB%BF%E7%9C%9F%E8%BF%90%E8%A1%8C%E5%8E%9F%E7%90%86.md#1-1), lines 1 to 200

Read [](file:///home/coder/IndustrialPlanner/.docs/common/%E4%BB%BF%E7%9C%9F%E8%BF%90%E8%A1%8C%E5%8E%9F%E7%90%86.md#201-201), lines 201 to 400

Read [](file:///home/coder/IndustrialPlanner/.docs/common/%E4%BB%BF%E7%9C%9F%E8%BF%90%E8%A1%8C%E5%8E%9F%E7%90%86.md#401-401), lines 401 to 600

以上就是 仿真运行原理.md 的完整内容。这是一份 **传送带传输模型 v2** 的技术文档，共 15 个章节，约 600 行。

下面是对文档核心内容的摘要：

---

## 核心设计理念

v2 模型用 **Link + 配方 + 缓存** 三大通用原语替代 v1 中物流设备专属规则，使所有设备（传送带、管道、分流器、生产设备、仓库等）统一在同一求解框架下。

## 三个核心原语

| 原语 | 说明 |
|------|------|
| **缓存类型** | `ingredient`（输入端）、`product`（输出端）、`universal`（双向，如反应池） |
| **配方类型** | `immediate-consume`（0% 时立即扣原料）与 `reserved-item`（100% 时消耗，如传送带搬运） |
| **Link** | `share-all`（共享存储内容）、`share-cap`（仅共享容量上限） |

## Tick 执行阶段（共 6 步）

1. **推进阶段** — 所有设备推进运行进度
2. **生成求解图** — 按缓存组初始化节点，合并端口 `acceptRule`/`count` 到边
3. **除环** — 打破所有环路
4. **分层逆向求解 + 剪枝** — 从终点逆向 BFS，先做入口选择再做出口选择（预扣语义）
5. **移动物品阶段** — 只移动 `shadow-pull = accept` 且 `shadow-push = accept` 的边
6. **二次结算配方阶段** — 处理进度 100% 的配方，消耗原料/产生产物

## 关键机制

- **缓存组 = 求解图节点**，组内槽位互斥（同一物品只进一个槽），跨组不互斥
- **分层逆向遍历**：从出度为 0 的终点开始，逆向搜索锚点节点，严格传送带/管道节点作为从属路径一并处理
- **预扣语义**：下游先于上游被处理，从上游的 output-entries 中预定物品，保证确定性
- **除环**：优先删除有环外出口的节点的环内出边，若仍有环则全删环边

## 设备参数化

所有设备行为均由通用原语 + 端口配置组合，无需求解器特例：

| 设备 | 缓存组 | 节点数 |
|------|--------|--------|
| 协议存储箱 | 6 组 × 1 槽 | 6 节点 |
| 反应池 | 1 组 × N 槽（universal） | 1 节点 |
| 传送带 | 2 组（ingredient + product） | 2 节点 |
| 仓库 | 1 组 × 所有物品槽位 | 1 节点 |

---

如果你需要深入了解某个具体章节，或者需要基于此文档进行代码实现，请告诉我！

# User: 在实现该文件的功能前,首先需要搭建如下架构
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

GitHub Copilot: # 仿真架构设计（纯设计稿，不涉及代码）

---

## 一、整体架构概览

```
┌──────────────┐     Contract Action      ┌──────────────┐
│   Main Thread │ ───────────────────────→ │   Worker      │
│   (Renderer)  │ ←─────────────────────── │   (Sim Loop)  │
└──────────────┘    Action: getTickSnapshot│              │
       │                                   └──────────────┘
       │ ① World Document Snapshot 变化            │
       │    或 用户发出"启动仿真"指令               │
       ▼                                           │
   编译拓扑图                                       │
   (Compile-time)                                  │
       │                                           │
       │  ② 发送 TopologyGraph                     │
       └──────────────────────────────────────────→│
                                                   │
                                              ③ 逐 tick 运行
                                                 每 tick 产出快照
                                                 最多保存 180 个
```

**触发时机（二选一即触发拓扑重编译 + 发送）：**

1. 通过 Simulation Contract 的 action 发出仿真启动指令
2. World Document 的 snapshot 发生变化（用户在编辑器中增删改设备/连线）

---

## 二、编译期 vs 运行时 分析

### 2.1 编译期即可确定（写入 TopologyGraph，Worker 只读不写）

| 范畴 | 内容 | 来源 |
|------|------|------|
| **节点** | 设备 → 缓存组 → 节点 的映射 | 设备类型定义 + 缓存组配置 |
| **节点** | 每个节点的 `cacheType`（ingredient / product / universal） | 设备类型定义 |
| **节点** | 每个槽位的 `capacity`（持久容量上限） | 设备参数 |
| **节点** | 每个槽位的 `lock`（持久物品锁，如仓库槽位、存储箱固定槽位） | 设备/世界配置 |
| **边** | 端口的拓扑连接关系（source → target） | World Document 中的连线布局 |
| **边** | 边的 `acceptRule`（两端 port 的 acceptRule 取 AND） | port 配置合并，规则见 §5.2 |
| **边** | 边的 `count`（min(sourcePort.count, targetPort.count)） | port 配置合并 |
| **Link** | `share-cap` 关联（如传送带 ingredient ↔ product） | 设备类型定义 |
| **Link** | `share-all` 关联（如暗管进出口、仓库取货口 ↔ 仓库槽位） | 设备类型定义 |
| **设备级** | `recipe` 定义（配方类型 immediate-consume / reserved-item、原料、产物、耗时） | 设备配置 |
| **设备级** | `submissionMode`（不提交 / 每次提交 / 每 N 秒提交） | 设备配置 |
| **设备级** | 是否为"功能设备"（供电桩、存取线基段、存取线源桩 — 不参与节点/边） | 设备类型 |
| **节点** | 槽位在组内的定义顺序（决定 entry 遍历顺序） | 设备类型定义 |
| **节点** | 节点所属的"严格传送带"/"严格管道"标记（影响分层遍历） | 设备类型 |

**关键结论：** 拓扑图一旦编译完成就是**不可变的**。Worker 不会修改拓扑图，只在其上叠加运行时状态。

### 2.2 每个 Tick 运行时确定

| 范畴 | 内容 | 依赖的动态状态 |
|------|------|---------------|
| **节点能力** | `ordered-port-input-capacities` entries 列表 | 槽位当前物品数、reservedAmount、Link 对端状态 |
| **节点能力** | `ordered-port-output-supplies` entries 列表 | 槽位当前物品数、reservedAmount、Link 对端状态 |
| **节点能力** | entry 的 `accept-rule.exclude` 列表 | 同组其他槽位当前持有的物品类型 |
| **节点能力** | entry 的 `amount` | 槽位空余量 / 可供应量（受容量、预定、Link 约束） |
| **图结构** | 哪些节点实际进入求解图（空能力节点不进入） | 节点能力是否全空 (§5.7) |
| **除环** | 哪些边属于环、哪些边被删除 | 当前实际参与求解的节点集合 |
| **分层** | 终点节点集合（出度为 0） | 当前节点的 portOutputSupplies 是否为空 |
| **分层** | 逆向遍历的锚点、从属路径、层级 | 哪些节点能力非空、边方向 |
| **入口选择** | 每条入边的 `shadow-pull = accept / uncertain` | 上游 output-entries、下游 input-entries 的运行时状态 |
| **出口选择** | 每条出边的 `shadow-push = accept / uncertain` | shadow-pull 结果 + output-entries 运行时状态 |
| **移动物品** | 实际发生传递的边、传递物品、数量 | shadow-pull + shadow-push 均为 accept |
| **配方** | 配方进度推进 | 上一 tick 进度 + 本 tick 增量 |
| **配方** | 原料消耗 / 产物输出 | 进度 = 100% 时的缓存空间检查 |
| **block** | 设备是否 block | 本 tick 是否发生交互 / 配方是否卡在 100% |

**关键结论：** 求解过程中涉及的所有"能力列表"、"entry 选择"、"shadow 状态"都是纯运行时概念，均不需要写入拓扑图。

---

## 三、编译后拓扑图类型设计

### 3.1 顶层结构

```
TopologyGraph {
  nodes:       TopoNode[]       // 所有节点（含空节点，未剪枝）
  edges:       TopoEdge[]       // 所有端口连接导出的边
  links:       TopoLink[]       // 所有 share-cap / share-all 关联
  devices:     TopoDevice[]     // 设备级元数据（配方、提交模式等）
  warehouse:   TopoWarehouse    // 仓库节点引用（特殊全局设备）
  meta: {
    nodeIndex:  Map<NodeId, number>   // nodeId → nodes 数组下标
    edgeIndex:  Map<EdgeId, number>   // edgeId → edges 数组下标
    deviceIndex: Map<DeviceId, number> // deviceId → devices 数组下标
    deviceNodes: Map<DeviceId, NodeId[]> // 每个设备拥有哪些节点
    nodeDevice:  Map<NodeId, DeviceId>   // 每个节点属于哪个设备（反向索引）
  }
}
```

### 3.2 节点 — `TopoNode`

```
TopoNode {
  nodeId:        NodeId             // 确定性 ID（见 §3.8）
  deviceId:      DeviceId           // 所属设备

  // === 缓存组静态属性 ===
  cacheGroupIndex: number           // 在该设备内的缓存组序号
  cacheType:       'ingredient' | 'product' | 'universal'

  // === 槽位静态属性（每个槽位一条，数组顺序 = 遍历顺序） ===
  slots:          TopoSlot[]

  // === 分层遍历辅助标记（编译期预分类） ===
  isStrictConveyor:  boolean        // 是否为严格传送带节点
  isStrictPipe:      boolean        // 是否为严格管道节点
  // 都不是 = 锚点节点

  // === 设备级配置快照（从 TopoDevice 冗余过来方便查询） ===
  submissionMode:   'none' | 'each-submit' | 'periodic'
}
```

### 3.3 槽位 — `TopoSlot`

```
TopoSlot {
  slotIndex:    number              // 该槽位在缓存组内的序号（决定 entry 顺序）

  // === 持久容量 ===
  capacity:     number              // 槽位容量上限（持久不变）

  // === 持久锁（编译期已知） ===
  lock:         ItemId | null       // null = 自由槽位
                                    // ItemId = 仓库槽位锁定某物品 / 存储箱固定槽位

  // === Link 引用（只存引用，实际查找通过 TopologyGraph.links） ===
  shareCapLinkIds:  LinkId[]        // 参与哪些 share-cap Link
  shareAllLinkIds:  LinkId[]        // 参与哪些 share-all Link
}
```

### 3.4 边 — `TopoEdge`

```
TopoEdge {
  edgeId:         EdgeId            // 确定性 ID

  sourceNodeId:   NodeId
  targetNodeId:   NodeId

  // === 端口配置合并结果（编译期确定，见 §5.2） ===
  acceptRule: {
    base:    'any' | 'solid' | 'liquid' | { itemId: ItemId }
    exclude: ItemId[]               // 编译期 fill: []，运行时 fill: 见 §7.1
  }
  count:          number | 'unlimited'   // min(sPort.count, tPort.count)

  // === 来源端口引用（调试/追溯用） ===
  sourcePortId:   PortId
  targetPortId:   PortId
}
```

> **重要：** `acceptRule.exclude` 在编译期始终为空数组 `[]`。运行时由同组其他槽位的物品类型动态填充。但该字段写在边上而非节点上是为了避免运行时每次都重新分配对象——Worker 可以原地修改 exclude 列表再还原。

**修正意见：** `exclude` 更适合放在**运行时动态计算的 entry** 中，边上只保留编译期确定的 `acceptRule.base`。运行时入口选择时用 `edge.acceptRule`（仅有 base）与动态 entry 的 `accept-rule`（含 exclude）匹配。这样边完全不可变。

### 3.5 Link — `TopoLink`

```
TopoLink {
  linkId:       LinkId
  linkType:     'share-cap' | 'share-all'

  // === 参与方（槽位引用） ===
  participants: {
    nodeId:     NodeId
    slotIndex:  number
  }[]
}
```

### 3.6 设备 — `TopoDevice`

```
TopoDevice {
  deviceId:       DeviceId
  deviceType:     DeviceType           // 设备类型枚举

  // === 是否为功能设备 ===
  isFunctional:   boolean              // true = 不参与节点/边生成

  // === 配方（一个设备当前只有一个配方运行） ===
  recipe:         TopoRecipe | null    // null = 无配方

  // === 与缓存组的对应 ===
  cacheGroups: {
    groupIndex:   number
    cacheType:    'ingredient' | 'product' | 'universal'
    nodeId:       NodeId              // 该组对应的节点 ID
  }[]
}
```

### 3.7 配方 — `TopoRecipe`

```
TopoRecipe {
  recipeId:       string

  // === 配方类型 ===
  consumeMode:    'immediate-consume' | 'reserved-item'

  // === 原料（从哪些 ingredient 缓存取） ===
  ingredients: {
    nodeId:       NodeId
    slotIndex:    number
    itemId:       ItemId
    amount:       number
  }[]

  // === 产物（写入哪些 product 缓存） ===
  products: {
    nodeId:       NodeId
    slotIndex:    number
    itemId:       ItemId
    amount:       number
  }[]

  // === 耗时 ===
  durationTicks:  number              // 配方需要的 tick 数
}
```

### 3.8 仓库 — `TopoWarehouse`

```
TopoWarehouse {
  nodeId:         NodeId              // 仓库组节点 ID

  // === 仓库槽位 = 所有已注册物品各一个 ===
  slots: {
    itemId:       ItemId
    slotIndex:    number
    capacity:     number              // 仓库通常无上限，用极大值表示
  }[]
}
```

### 3.9 确定性 ID 算法

| ID 类型 | 生成规则 |
|---------|---------|
| `NodeId` | `hash(deviceId + ":" + cacheGroupIndex)` 或直接用 `"${deviceId}_g${cacheGroupIndex}"` |
| `EdgeId` | `hash(sourceNodeId + "→" + targetNodeId + ":" + sourcePortId + ":" + targetPortId)` |
| `LinkId` | `hash(linkType + sorted(participants.map(p => p.nodeId + ":" + p.slotIndex)).join(","))` |
| `PortId` | 直接使用 World Document 中的 port ID |

> 核心原则：只要 World Document 中设备属性、连线关系未变，编译出的拓扑图完全一致（包括所有 ID）。

---

## 四、每 Tick 快照格式设计

### 4.1 顶层

```
TickSnapshot {
  tickNumber:     number                    // 第几个 tick（从 0 开始）
  
  // === 全量设备状态（用于还原/展示） ===
  deviceStates:   DeviceStateSnapshot[]
  
  // === 本 tick 发生的事件 ===
  transfers:      ItemTransfer[]            // 本 tick 实际发生的物品传递
  recipeEvents:   RecipeEvent[]             // 本 tick 配方相关事件
  
  // === 全局统计 ===
  blockedDevices: DeviceId[]                // 本 tick block 的设备
  totalItems:     number                    // 系统中物品总数（可选）
}
```

### 4.2 设备状态快照

```
DeviceStateSnapshot {
  deviceId:       DeviceId

  // === 每个缓存组的槽位状态 ===
  cacheGroups: {
    groupIndex:   number
    slots:        SlotStateSnapshot[]
  }[]

  // === 配方运行状态 ===
  recipeState:    RecipeStateSnapshot | null
}
```

### 4.3 槽位状态快照

```
SlotStateSnapshot {
  slotIndex:      number

  // === 槽位内容 ===
  itemType:       ItemId | null             // null = 空槽
  count:          number                    // 当前物品数量

  // === 预定（仅 reserved-item 配方生效期间非零） ===
  reservedAmount: number                    // 被配方预定的数量，该部分不可被其他出边取走
}
```

> **为什么不存 `accept-rule` 和 entry 信息？** 这些都是从 `itemType`、`count`、`reservedAmount` + 同组其他槽位状态**纯函数推导**出来的，不需要存入快照。Worker 内部可以按需推导，快照只需保留最小必要状态。

### 4.4 物品传递

```
ItemTransfer {
  edgeId:         EdgeId
  fromNodeId:     NodeId
  fromSlotIndex:  number
  toNodeId:       NodeId
  toSlotIndex:    number
  item:           ItemId
  amount:         number
}
```

### 4.5 配方事件

```
RecipeEvent {
  deviceId:       DeviceId
  type:           'started' | 'completed' | 'stalled'
  // started:  配方从 idle 启动，进度 = 0%
  // completed: 进度到达 100% 且产物成功输出
  // stalled:  进度到达 100% 但产物无法输出（block）
  recipeId:       string
}
```

### 4.6 配方状态快照

```
RecipeStateSnapshot {
  recipeId:       string
  progress:       number                    // 0–100 的百分比
  state:          'idle' | 'running' | 'completed-stalled'
  // idle:               无配方运行
  // running:            正在运行（进度 0–99%）
  // completed-stalled:  进度 100% 但无法输出，卡住
}
```

---

## 五、Worker 内部运行时状态（不写入快照）

Worker 在每个 tick 求解过程中需要的临时状态：

```
PerTickWorkingState {
  // === 从快照状态 + 拓扑图推导的节点能力（每个 tick 重建） ===
  nodeStates: Map<NodeId, {
    // ordered-port-input-capacities entries
    inputEntries: {
      slotIndex:    number
      acceptRule:   { base, exclude: ItemId[] }   // exclude 动态填充
      amount:       number                         // 受容量、Link、预定约束
    }[]
    
    // ordered-port-output-supplies entries  
    outputEntries: {
      slotIndex:    number
      item:         ItemId
      amount:       number                         // count − reservedAmount，受 Link 约束
    }[]
    
    solveResult:   'uncertain' | 'solved-run' | 'solved-block'
  }>

  // === 边临时状态 ===
  edgeStates: Map<EdgeId, {
    shadowPull:    'uncertain' | 'accept'
    shadowPush:    'uncertain' | 'accept'
    matchedSlot:   { fromSlot, toSlot } | null
  }>

  // === 除环结果 ===
  removedEdges:   Set<EdgeId>

  // === 分层遍历顺序 ===
  layers:         NodeId[][]
}
```

---

## 六、数据流总结

```
                    ┌─────────────────────┐
                    │   World Document     │
                    │  (设备 + 连线 + 配置) │
                    └────────┬────────────┘
                             │
                    ① 编译（Main Thread）
                             │
                             ▼
                    ┌─────────────────────┐
                    │   TopologyGraph      │
                    │  (不可变, 发往Worker) │
                    └────────┬────────────┘
                             │
                    ② postMessage
                             │
                             ▼
              ┌──────────────────────────┐
              │        Worker             │
              │                           │
              │  ③ 初始化:                │
              │     slotStates = 初始状态  │
              │     recipeStates = idle   │
              │                           │
              │  ④ 每 tick 循环:          │
              │     a. 推进配方进度        │
              │     b. 编译 nodeStates     │
              │        (从 slotStates 推导)│
              │     c. 除环                │
              │     d. 分层逆向求解        │
              │     e. 移动物品            │
              │     f. 二次结算配方        │
              │     g. 产出 TickSnapshot   │
              │     h. 写入环形缓冲区(180) │
              │                           │
              │  ⑤ 响应 getTickSnapshot:  │
              │     返回指定 tick 的快照    │
              └──────────────────────────┘
```

---

## 七、开放问题（供审阅时讨论）

1. **协议核心的拆解时机**：§14.5 描述协议核心在运行态拆解为多个仓库取货口/存货口节点。这个拆解放到编译期（拓扑图编译时完成）还是 Worker 初始化时？建议放在编译期，因为拆解规则是确定性的。

2. **exclude 的归属**：目前设计将 `exclude` 从边的 `acceptRule` 中移除，改为运行时动态计算在 entry 的 `accept-rule` 中。是否同意？

3. **快照粒度**：当前设计每个 tick 保存全量设备状态。若 180 个 tick 的快照内存占用过大，可考虑只存增量（diff），但会增加 getTickSnapshot 的还原复杂度。是否需要现在就考虑增量存储？

4. **仓库初始库存**：仓库初始库存从哪里读取？是 World Document 的一部分，还是仿真启动时通过额外配置传入？

5. **Tick 速率**：Worker 中每个 tick 是尽可能快跑还是按某种真实时间速率（如 60 tick/s）推进？这影响是否需要 `setInterval` 还是纯 `while` 循环。

---

请审阅以上设计，我可以根据反馈进行调整。