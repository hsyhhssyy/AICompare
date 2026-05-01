# User: 
咨询一个问题,你觉得对localstorage和indexxeddb持久化内容的migration,是每个组件自己负责?还是统一?
主要是持久化本身是各自负责的

GitHub Copilot: 这是一个很好的架构设计问题。让我先看看你项目当前的持久化架构，再给出建议。 

探索持久化架构

Read [](file:///home/coder/IndustrialPlanner/src/shared/storage)

Read [](file:///home/coder/IndustrialPlanner/src/shared)

Read [](file:///home/coder/IndustrialPlanner/src/app/state/storage-hook.ts)

Read [](file:///home/coder/IndustrialPlanner/src/editor/storage-hook.ts)

Read [](file:///home/coder/IndustrialPlanner/src/editor/document-storage.ts)

让我直接探索代码库。 

Searched for regex `localStorage|indexedDB|IndexedDB|IDBDatabase`, 20 results

Searched for files matching `**/storage*`, 3 matches

Read [](file:///home/coder/IndustrialPlanner/src/app/state/storage-hook.ts#1-1), lines 1 to 100

Read [](file:///home/coder/IndustrialPlanner/src/editor/storage-hook.ts)

Read [](file:///home/coder/IndustrialPlanner/src/editor/document-storage.ts)

Read [](file:///home/coder/IndustrialPlanner/src/shared/storage)

Read [](file:///home/coder/IndustrialPlanner/src/shared/storage/browser-storage.ts#1-1), lines 1 to 100

Read [](file:///home/coder/IndustrialPlanner/src/shared/storage/index.ts)

Read [](file:///home/coder/IndustrialPlanner/src/shared/storage/browser-storage.ts#100-100), lines 100 to 200

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/settings-dialog-state.ts#1-1), lines 1 to 100

Read [](file:///home/coder/IndustrialPlanner/src/app/state/state-impl.ts#1-1), lines 1 to 100

Read [](file:///home/coder/IndustrialPlanner/src/editor/state-impl.ts#1-1), lines 1 to 100

现在我对项目持久化架构有了清晰的了解，可以给出建议了。

---

## 当前架构分析

你的项目目前有 **4 个独立的持久化点**，各自管理：

| 组件 | 介质 | Key/Store | 迁移策略 |
|---|---|---|---|
| `app/state/storage-hook.ts` | localStorage | `v3-app-settings` / `v3-workbench-state` | `normalizePersistedXxx` 字段级校验 |
| `editor/storage-hook.ts` | localStorage | `v1-editor-persist-state` | 无 |
| `editor/document-storage.ts` | IndexedDB | `worddocument` | `normalizeWorldDocument` + `isWorldDocumentLike` |
| `app/shell/settings-dialog-state.ts` | localStorage | `v3-user-settings-dialog` | 无 |

---

## 我的建议：**各自负责，但统一基础设施**

### 为什么不要完全统一？

1. **持久化数据的 schema 差异太大** — `AppSettings`（布尔/枚举开关）和 `WorldDocument`（嵌套实体图）的迁移逻辑完全不同，强行统一会引入不必要的抽象复杂度。

2. **演化节奏不同** — App settings 可能频繁加字段，WorldDocument 的 schema 变更则慎重得多。各自独立迁移不会互相阻塞。

3. **你已经有了正确的方向** — key 名自带版本号（`v1-`、`v3-`），每个 hook 内部有 normalize 逻辑。这是标准做法。

### 但需要统一的「基础设施」

你缺的不是统一的迁移调度，而是 **统一的迁移协议**。现在 `shared/storage/browser-storage.ts` 只提供裸读写，调用方各自手写 normalize。建议在 `shared/storage/` 加一层轻量协议：

```typescript
// shared/storage/migration.ts

export interface StorageMigration<T> {
  /** 持久化 key 中的版本号，如 "v3" */
  version: number;
  /** 从任意旧版本迁移到当前版本 */
  migrate: (raw: unknown) => T;
}

export interface VersionedStorageSlot<T> {
  key: string;
  currentVersion: number;
  migrations: StorageMigration<T>[];
}
```

然后 `readFromLocalStorage` 调用方变成：

```typescript
// 统一模式：读取 → 检测版本 → 按链迁移 → 得到当前类型
function readWithMigration<T>(slot: VersionedStorageSlot<T>): T | null {
  const raw = readFromLocalStorage(slot.key);
  if (raw === null) return null;
  // 取 raw 中存储的版本号，从对应 migration 开始链式迁移
  return applyMigrations(raw, slot.migrations);
}
```

### 推荐的落地方式

保持现状的基础上，做两件事：

1. **在 `shared/storage/` 中提供 `StorageMigration` 协议和 `readWithMigration/saveWithVersion` 工具函数**（如上面的伪代码）。不强制所有组件使用，但鼓励新的持久化点采用。

2. **每个组件的 storage-hook.ts 继续拥有自己的 normalize/migration 逻辑**，但基于统一工具函数实现。例如 `app/state/storage-hook.ts` 的 `normalizePersistedAppSettings` 本质上就是 `v3` 的 migration 函数。

### 总结

> **「各自负责迁移逻辑 + 统一迁移基础设施」**

这是 React/Redux 社区（Redux Persist migrations）、IndexedDB 社区（Dexie.js versioning）都验证过的模式。你的项目规模（4 个持久化点）完全不需要一个中央调度器，但把 normalize 模式抽象成可复用的工具函数，能减少未来的样板代码和遗漏风险。

# User: 你先给我列出一个修改计划，先不要修改，我看一下

GitHub Copilot: 让我先完整阅读相关文件，确保计划准确。 

Searched for files matching `**/src/tests/shared/*storage*`, 1 match

Read [](file:///home/coder/IndustrialPlanner/src/app/state/storage-hook.ts#100-100), lines 100 to 138

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/settings-dialog-state.ts#100-100), lines 100 to 250

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/settings-dialog-state.ts#250-250), lines 250 to 400

Read [](file:///home/coder/IndustrialPlanner/src/tests/shared/browser-storage.test.ts)

Searched for files matching `**/src/shared/snapshot/*`, 1 match

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/settings-dialog-state.ts#400-400), lines 400 to 530

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/settings-dialog-state.ts#530-530), lines 530 to 620

Read [](file:///home/coder/IndustrialPlanner/src/shared/snapshot/snapshot-store.ts)

Searched for text `hookLocalstorage|hookDocumentStorage|normalizePersisted` (`**/src/tests/**`), no results

Read [](file:///home/coder/IndustrialPlanner/src/tests/shared/fake-indexed-db.ts#1-1), lines 1 to 50

好，以下是我的修改计划。请审阅后告诉我是否可以开始。

---

## 修改计划：统一迁移基础设施

### 目标

在 `shared/storage/` 中新增轻量迁移协议和工具函数，不改动现有 4 个持久化点的业务逻辑，只提供可复用的基础设施。

---

### 涉及文件

| 操作 | 文件 | 说明 |
|---|---|---|
| **新增** | `src/shared/storage/migration.ts` | 迁移协议定义 + 工具函数 |
| **新增** | `src/tests/shared/migration.test.ts` | 单元测试 |
| **修改** | index.ts | 导出新增的 migration 模块 |

---

### 1. 新增 `src/shared/storage/migration.ts`

核心设计：

```typescript
// === 类型定义 ===

/** 单个迁移步骤：从任意旧版本迁到当前版本 */
export interface StorageMigration<T> {
  /** 迁移后的目标版本号 */
  version: number;
  /** 迁移函数，接收未知原始数据，返回迁移后的数据 */
  migrate: (raw: unknown) => T;
}

/** 一个持久化槽位的完整描述 */
export interface VersionedStorageSlot<T> {
  /** localStorage key 或 IndexedDB 的 key */
  key: string;
  /** 当前最新版本号 */
  currentVersion: number;
  /** 迁移链，按 version 升序排列 */
  migrations: StorageMigration<T>[];
}

/** 带版本号的存储包装 */
interface VersionedPayload<T> {
  _v: number;
  data: T;
}
```

工具函数：

```typescript
/** 从 localStorage 读取并按迁移链处理 */
export function readFromLocalStorageWithMigration<T>(
  slot: VersionedStorageSlot<T>,
): T | null;

/** 写入 localStorage，自动附加 _v 版本号 */
export function saveToLocalStorageWithVersion<T>(
  slot: VersionedStorageSlot<T>,
  value: T,
): T;

/** 从 IndexedDB 读取并按迁移链处理 */
export async function readFromIndexedDbWithMigration<T>(
  location: IndexedDbStorageLocation,
  slot: VersionedStorageSlot<T>,
): Promise<T | null>;

/** 写入 IndexedDB，自动附加 _v 版本号 */
export async function saveToIndexedDbWithVersion<T>(
  location: IndexedDbStorageLocation,
  slot: VersionedStorageSlot<T>,
  value: T,
): Promise<T>;
```

核心逻辑：

```
readWithMigration(slot):
  1. 从存储读取 raw
  2. 如果是 VersionedPayload → 取 raw._v 和 raw.data
  3. 如果只是裸数据 → _v = 0（视为未版本化的旧数据）
  4. 从 slot.migrations 中找到 version > _v 的所有迁移步骤
  5. 链式执行 migrate(raw) → migrate(result) → ...
  6. 返回最终结果

saveWithVersion(slot, value):
  1. 包装为 { _v: slot.currentVersion, data: value }
  2. 写入存储
```

### 2. 新增 `src/tests/shared/migration.test.ts`

测试用例：

| 用例 | 覆盖 |
|---|---|
| 无版本号旧数据 → 链式迁移到最新版 | v0 → v1 → v2 |
| 已是最新版本 → 不执行迁移 | v2 直接返回 |
| 部分迁移（v1 数据 → 执行 v2 migration） | 中间版本起迁 |
| 数据损坏 / null → 返回 null | 容错 |
| round-trip（写入后读回） | save → read 一致性 |
| localStorage 和 IndexedDB 两种介质 | 双介质覆盖 |
| 迁移链为空 → 直接返回 raw | 边界 |

### 3. 修改 index.ts

新增导出：

```typescript
export {
  readFromLocalStorageWithMigration,
  saveToLocalStorageWithVersion,
  readFromIndexedDbWithMigration,
  saveToIndexedDbWithVersion,
} from "@/shared/storage/migration";

export type {
  StorageMigration,
  VersionedStorageSlot,
} from "@/shared/storage/migration";
```

---

### 不做什么

- **不改动** `app/state/storage-hook.ts`、`editor/storage-hook.ts`、`editor/document-storage.ts`、`app/shell/settings-dialog-state.ts` 中的现有逻辑
- **不强制** 现有组件切换新协议
- **不做** 中央调度器、注册表、自动发现等重机制

现有组件的 normalize 函数在后续需要时可以自然替换为 `readFromLocalStorageWithMigration`，但那是另一个 PR 的事。

---

### 预计工作量

- `migration.ts`：约 120 行
- `migration.test.ts`：约 180 行
- index.ts：约 10 行新增

总计约 310 行，纯增量，零破坏性。

---

请审阅，有任何调整意见直接说。