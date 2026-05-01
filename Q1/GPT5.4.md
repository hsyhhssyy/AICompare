# User: 
咨询一个问题,你觉得对localstorage和indexxeddb持久化内容的migration,是每个组件自己负责?还是统一?
主要是持久化本身是各自负责的

GitHub Copilot: 先看一下仓库里现有的持久化抽象和约束，确认这个问题在你当前架构下更适合落在哪一层。

Searched for files matching `**/src/**/*storage*`, 5 matches

Searched for regex `localStorage|indexedDB|IndexedDB|idb|storage` (`**/src/**`), 100 results

Read [](file:///home/coder/IndustrialPlanner/.claude/rules/AGENT.md)

我已经定位到当前实现：localStorage 是按功能模块各自读写，但底层有共享 storage 抽象。接下来读几个关键文件，判断 migration 现在适合放在“各自 schema 负责人”还是“统一执行器”这一层。

Read [](file:///home/coder/IndustrialPlanner/src/app/state/storage-hook.ts)

Read [](file:///home/coder/IndustrialPlanner/src/shared/storage/browser-storage.ts)

Read [](file:///home/coder/IndustrialPlanner/src/editor/storage-hook.ts)

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/settings-dialog-state.ts#1-1), lines 1 to 460

Read [](file:///home/coder/IndustrialPlanner/src/editor/document-storage.ts)

现有代码已经给了一个很清晰的信号：每块状态自己定义 normalize 或 hydrate，但底层读写 API 是共享的。再补最后一段 settings-dialog 的持久化逻辑，我就可以给出更具体的建议。

Searched for regex `hydrate\(|saveToLocalStorage|PersistedUserSettingsDialogState|schemaVersion|normalize` (`**/src/app/shell/settings-dialog-state.ts`), 23 results

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/settings-dialog-state.ts#540-540), lines 540 to 620

如果“持久化本身就是各自负责”，那我建议是：

迁移策略统一，迁移实现分散。

更具体一点，不是“每个组件各写各的、完全无约束”，也不是“所有迁移都集中到一个全局大管家里”。比较稳的边界是：

1. 每个持久化数据的 owning slice 自己负责它的 schema migration
2. 统一提供一套 migration 机制和约定
3. 只有跨多个 slice 的一致性迁移，才升到统一协调层

你现在仓库里的实现，其实已经偏向这个方向了：

storage-hook.ts 里，app settings 和 workbench state 都是在各自模块里做 normalize；
settings-dialog-state.ts 里，settings dialog 也是自己 hydrate 自己的持久化结构；
document-storage.ts 里，world document 也有自己的 normalizeWorldDocument。

这说明当前 shared storage 更像“传输层/IO 层”，而不是“数据语义层”。既然数据语义是分散拥有的，migration 也应该跟着数据所有权走，不应该塞进一个不知道业务含义的全局 storage 工具里。

我会这样划分职责：

统一层负责什么：
1. 统一 version 字段约定，比如每份持久化数据都带 schemaVersion
2. 统一迁移接口，比如 migrate(fromVersion, raw) -> next
3. 统一读取流程，比如 read -> detect version -> run migrations -> validate -> fallback
4. 统一异常处理、日志、降级策略
5. IndexedDB 的库版本升级、store/index 创建这类“容器 schema”变更

各模块自己负责什么：
1. 自己那份数据结构的版本定义
2. 从 v1 到 v2、v2 到 v3 的具体字段迁移
3. 迁移后的语义校验和默认值补齐
4. 是否兼容旧字段、是否丢弃非法数据

这背后的原因很直接：migration 不是存储问题，本质上是数据语义演进问题。谁最懂这份数据，谁就该写迁移。

有两个例外场景，应该统一做：

1. 一次迁移要同时改多个 key / 多个 store，并且它们之间有一致性要求
比如一个 document id 改了，同时还要改 lastOpenedDocumentId、recentDocuments、snapshot cache。这种不能让每个模块各迁各的，容易出现半迁移状态。

2. IndexedDB 的结构层升级
比如新增 object store、index、改 keyPath，这属于数据库 schema，不属于某个业务组件，应该集中在 IndexedDB upgrade 入口统一管理。

所以如果你要落成代码层，我建议不是“每个组件自己随便 migrate”，而是这种模型：

1. shared/storage 提供统一的 persisted resource loader
2. 每个模块注册自己的 key/store、当前 schemaVersion、migration 列表、validate 函数
3. 读取时由统一 loader 跑流程，但真正的 migration steps 还是模块自己提供

一句话总结：

如果是“某份持久化数据内部字段怎么演进”，归 owning module；
如果是“存储系统怎么升级、怎么协调多个持久化单元一起迁移”，归统一基础设施。

按你现在这个项目的结构，我会明确反对“每个组件完全独立随手写 migration”，也同样不建议“把所有 migration 逻辑收口到一个全局 storage.ts”。最合适的是“局部定义，统一执行约定”。

如果你愿意，我可以下一步直接帮你把这套约定抽成一个最小可落地的 migration API，顺手贴合你现在的 browser-storage.ts 和几个现有持久化点给出具体设计。

# User: 你先给我列出一个修改计划，先不要修改，我看一下

GitHub Copilot: 修改计划如下，先不动代码。

1. 先统一迁移职责边界。
把“谁定义迁移”和“谁执行迁移”拆开：各业务模块负责自己那份持久化数据的版本演进规则，公共存储层只负责统一读取流程、版本分发、异常降级和日志。这个边界会落在 browser-storage.ts、storage-hook.ts、document-storage.ts、settings-dialog-state.ts。

2. 设计一套最小 migration 协议。
约定每份持久化内容都有当前版本、迁移链、最终校验三个概念。读取流程统一变成：读原始值 -> 识别版本 -> 按步迁移 -> 校验 -> 回退默认值。这里先尽量做成薄抽象，避免把业务语义塞进公共 storage 层。

3. 先改 localStorage 侧的两个典型入口。
优先把 storage-hook.ts 和 settings-dialog-state.ts 接到统一协议上，因为这两处现在已经各自有 normalize 或 hydrate，改造成本最低，也最能验证方案是否顺手。

4. 再改 IndexedDB 文档持久化入口。
把 document-storage.ts 从“读出后手动 normalize”切到同一套迁移入口，但保留文档对象自己的 schema 迁移逻辑。这样可以验证这套方案是否同时适用于 localStorage 和 IndexedDB 两类存储。

5. 明确容器级升级和数据级升级的分工。
IndexedDB 的 database version、object store 创建这类升级仍留在 browser-storage.ts；WorldDocument 之类业务数据的字段迁移继续归 document-storage.ts 或对应 owning module。这样避免把两种 version 混在一起。

6. 补测试，先覆盖迁移最容易出错的路径。
优先补三类测试：旧版本数据能升到新版本、非法数据会安全回退、缺字段但可恢复的数据会被补默认值。已有 storage 测试入口在 browser-storage.test.ts，业务侧测试再按 app 和 editor 各补一组。

7. 最后再决定是否抽公共 helper。
如果前三个接入点改完后发现样板代码仍然很多，再收一层公共 helper；如果每类数据差异很大，就保持“协议统一、实现分散”，避免过度抽象。

如果你认可这个方向，我下一步可以把计划再细化成“最小首批改动清单”，具体到先改哪些类型、哪些函数签名、哪些测试用例。