# User: 这套帮助面板机制，能否和设置面板共用同样的代码？这样好维护一些，体验也更统一。当前帮助页面做的更完善，我希望他的content可以指定tab数量和名称
这样tab标签的展示可以让这个窗口面板机制统一管理。
每个子组件只需要管理内容即可。
你看一下能这样抽象吗？先不要修改代码,先给出方案

GitHub Copilot: 我先完整对比两个面板的代码结构，然后给出抽象方案。 

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/settings-dialog-state.ts#1-1), lines 1 to 240

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/components/help-dialog.tsx#1-1), lines 1 to 250

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/components/settings-dialog.tsx#1-1), lines 1 to 360

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/components/settings-dialog.tsx#360-360), lines 360 to 420

Read [](file:///home/coder/IndustrialPlanner/src/app/shell/settings-dialog-state.ts#230-230), lines 230 to 260

——

## 方案分析

两相对比后，帮助面板和设置面板在 **框架层（chrome）** 上高度重叠，在 **内容与导航模型** 上不同。可以抽一个共享壳层，各自作为薄壳使用。

### 共性与差异

| 维度 | 帮助面板 | 设置面板 | 可否统一 |
|---|---|---|---|
| backdrop + 点击关闭 | ✅ | ✅ | ✅ 完全一致 |
| Escape 关闭 | ✅ | ✅ | ✅ 完全一致 |
| 标题栏 + 关闭按钮 | ✅ | ✅ | ✅ 完全一致 |
| 最大化/还原 | ✅ | ❌ | ✅ 可选能力 |
| 标题栏拖拽移动 | ✅ | ❌ | ✅ 可选能力 |
| 沉浸式最大化（平板/手机） | ✅ | ❌ | ✅ 可选能力 |
| 标签页导航 | header pill 按钮 | sidebar tree | ✅ 变体控制 |
| 内容区切换方式 | 单个面板按 tab 切换 | 滚动所有分组 | ✅ 由父组件决定 |
| 内容形态 | 空占位段落 | 表单控件（select/switch/slider/keybinding） | ❌ 各自负责 |
| 状态管理 | runtime + workbench | 独立 Controller + localStorage | ❌ 各自负责 |

结论：**框架壳层可以全部共用，标签导航可以做成变体，内容区完全由各自子组件负责。**

---

### 拟抽离的 `DialogShell` 组件设计

```
DialogShell
├── 职责：所有窗口行为
│   ├── visible 控制渲染
│   ├── backdrop 点击关闭
│   ├── Escape 关闭
│   ├── 最大化/还原（可选，由 props 控制是否出现）
│   ├── 沉浸式最大化（可选，由 props 指定断点：'none' | 'mobile-tablet'）
│   ├── 标题栏拖拽移动（可选，窗口模式下生效）
│   └── body class 管理（拖拽中 is-dragging）
│
├── Props 输入：
│   ├── appHost, visible, onClose
│   ├── titleKey（标题文案键）
│   ├── maximized? / onToggleMaximized?（最大化相关）
│   ├── immersiveBreakpoint?（'none' | 'mobile-tablet'）
│   ├── tabs?（TabDescriptor[]）- 不传则无标签栏
│   ├── activeTabId? / onTabChange?
│   ├── headerActions?（ReactNode，插在关闭按钮左侧）
│   └── children（内容区 = 单个 ReactNode）
│
├── Tab 模型（最小契约）：
│   interface TabDescriptor {
│     id: string;
│     labelKey: string;
│   }
│   渲染位置：header 内标题右侧（当前帮助面板 pill 风格）
│
└── 样式：沿用当前 help-dialog-* 类名体系，命名改为通用前缀 dialog-shell-*
```

### 如何使用

**帮助面板** 会变成约 40 行的薄壳：
```tsx
<DialogShell
  appHost={appHost}
  visible={helpDialog.visible}
  onClose={appHost.internalActions.closeHelpDialog}
  titleKey="helpDialog.title"
  maximized={appHost.state.workbench.helpDialogMaximized}
  onToggleMaximized={appHost.internalActions.toggleHelpDialogMaximized}
  immersiveBreakpoint="mobile-tablet"
  tabs={HELP_DIALOG_TABS}
  activeTabId={helpDialog.activeTab}
  onTabChange={appHost.internalActions.setHelpDialogTab}
>
  <HelpTabPanel activeTabId={helpDialog.activeTab} />
</DialogShell>
```

**设置面板** 可以沿用现有 Controller 体系，只把外壳换成 DialogShell：
```tsx
<DialogShell
  appHost={appHost}
  visible={controller.isOpen}
  onClose={controller.close}
  titleKey="settingsDialog.title"
>
  {/* 现有 sidebar + 设置卡片内容 —— 不变 */}
  <SettingsContent controller={controller} />
</DialogShell>
```

设置面板暂时不接最大化/拖拽能力，但框架层面已经支持，后续加只需传 prop。

---

### 迁移计划

1. **新建** `src/app/shell/components/dialog-shell.tsx` — 把帮助面板里的 backdrop、header、拖拽、最大化逻辑迁入
2. **新建/改名样式** — 把 `help-dialog-*` 类名改为 `dialog-shell-*`，帮助面板和设置面板的样式适配到新类名
3. **重构 HelpDialog** — 变成 DialogShell + 内容子组件
4. **重构 SettingsDialog** — 变成 DialogShell + 现有内容
5. **更新测试** — 帮助面板的拖拽/最大化测试迁移到 DialogShell 测试；设置面板测试只关心内容

第 5 步可以做到测试数量不膨胀：拖拽和最大化行为只测 DialogShell 一遍。

---

如果这个方向没问题，下一步我可以按这个方案直接落地代码。

# User: 
状态管理里面,涉及到窗口本身的,比如最大化状态,上次拖动位置,尺寸等等,可以在壳层持久化,此外tab是唯一可选的组织样式,每一个tab都是一个独立的子组件, 设置面板里的那个分组,不是tab,是它组件内部的内容处理.  等于只有一个tab. 此外最大化等能力, 我希望设置也有,成为标准能力.

GitHub Copilot: 好的，我先把结论收拢，给出细化方案。

---

## 细化方案

### 一、壳层持久化：把窗口级状态统一纳入 `WorkbenchState`

当前 `helpDialogMaximized` 已在 `WorkbenchState` 中，扩展为每窗独立字段：

```ts
// domain/state/types.ts & app/state/state-impl.ts
export interface WorkbenchState {
  // …原有字段…
  readonly helpDialogMaximized: boolean;
  readonly helpDialogOffsetX: number;      // 新增：上次拖拽位置
  readonly helpDialogOffsetY: number;
  readonly settingsDialogMaximized: boolean; // 新增
  readonly settingsDialogOffsetX: number;    // 新增
  readonly settingsDialogOffsetY: number;    // 新增
}
```

- 所有字段由 storage-hook.ts 的 `normalizePersistedWorkbenchState` 统一做类型归一并持久化
- 拖拽位置只对非最大化状态有意义；最大化时壳层忽略位移
- 不再需要在 `HelpDialogStateReadWrite`（runtime）里放最大化标志——它已经从 runtime 移除过一次了，完全正确

### 二、`DialogShell` 组件契约

```ts
interface TabDescriptor {
  id: string;
  labelKey: string;
}

interface DialogShellProps {
  appHost: AppHost;
  visible: boolean;
  onClose: () => void;
  titleKey: string;

  // 最大化 —— 可选，不传则不显示按钮
  maximized?: boolean;
  onToggleMaximized?: () => void;

  // 沉浸式最大化断点 —— 可选
  immersiveBreakpoint?: "mobile-tablet" | "none";

  // 拖拽位置（持久化）—— 壳层在读/写这两个值
  offsetX?: number;
  offsetY?: number;
  onOffsetChange?: (x: number, y: number) => void;

  // 标签页 —— 长度 > 1 时在 header 显示 pill 标签栏，
  // 长度 = 1 或不传则不渲染
  tabs?: TabDescriptor[];
  activeTabId?: string;
  onTabChange?: (tabId: string) => void;

  // 内容区：每个 tab 对应一个面板
  children: ReactNode;  // 由父组件自己处理 tab 切换内容
}
```

**壳层不关心内容是什么**：帮助面板传一个 `<HelpTabPanel activeTabId={...} />` 作为 children，设置面板把自己原有的 sidebar + 表单卡片作为 children（设置只有概念上的一个 tab，不传 `tabs`，所以不渲染 pill 栏）。

### 三、壳层负责的通用行为

| 行为 | 实现位置 |
|---|---|
| backdrop 渲染、点击关闭、Escape 关闭 | DialogShell |
| 标题栏 + 关闭按钮 | DialogShell |
| 最大化/还原按钮（可选） | DialogShell |
| 沉浸式最大化（可选，根据 `immersiveBreakpoint` 加 class） | DialogShell |
| 标题栏拖拽移动（可选，有 `onOffsetChange` 时启用） | DialogShell |
| 拖拽时 body 加 class、拖拽结束清理 | DialogShell |
| tab pill 栏渲染与切换回调 | DialogShell |
| 最大化/拖拽状态读写持久化 workbench 字段 | DialogShell 通过 props 接收/回调，父组件负责写入 |

### 四、样式命名

- 当前帮助面板样式从 `.help-dialog-*` 改为 `.dialog-shell-*`
- 设置面板现有 `.settings-dialog-*` 样式逐步迁移到共享壳层类名
- 设置面板独有的 sidebar、表单卡片等样式保留在各自作用域内，不改

### 五、各面板如何接入

**帮助面板**（薄壳）：
```tsx
<DialogShell
  appHost={appHost}
  visible={helpDialog.visible}
  onClose={appHost.internalActions.closeHelpDialog}
  titleKey="helpDialog.title"
  maximized={appHost.state.workbench.helpDialogMaximized}
  onToggleMaximized={appHost.internalActions.toggleHelpDialogMaximized}
  immersiveBreakpoint="mobile-tablet"
  offsetX={appHost.state.workbench.helpDialogOffsetX}
  offsetY={appHost.state.workbench.helpDialogOffsetY}
  onOffsetChange={(x, y) => {
    appHost.internalActions.setHelpDialogOffset(x, y);
  }}
  tabs={HELP_DIALOG_TABS}
  activeTabId={helpDialog.activeTab}
  onTabChange={appHost.internalActions.setHelpDialogTab}
>
  <HelpTabPanels activeTabId={helpDialog.activeTab} />
</DialogShell>
```

**设置面板**（薄壳）：
```tsx
<DialogShell
  appHost={appHost}
  visible={controller.isOpen}
  onClose={controller.close}
  titleKey="settingsDialog.title"
  maximized={appHost.state.workbench.settingsDialogMaximized}
  onToggleMaximized={appHost.internalActions.toggleSettingsDialogMaximized}
  immersiveBreakpoint="mobile-tablet"
  offsetX={appHost.state.workbench.settingsDialogOffsetX}
  offsetY={appHost.state.workbench.settingsDialogOffsetY}
  onOffsetChange={(x, y) => {
    appHost.internalActions.setSettingsDialogOffset(x, y);
  }}
>
  {/* 原有 sidebar + 设置卡片内容 —— 几乎不动 */}
  <SettingsContent controller={controller} />
</DialogShell>
```

设置面板只有概念上的一个 tab，所以不传 `tabs`→壳层不渲染 pill 栏。设置面板的 sidebar 分组完全在自己内容区内部处理，壳层不知情。

### 六、新增的 Internal Action（最小集）

在 `AppInternalAction` 中追加两条：

```ts
toggleSettingsDialogMaximized: () => void;
setSettingsDialogOffset: (x: number, y: number) => void;
setHelpDialogOffset: (x: number, y: number) => void;
```

实现与现有 `toggleHelpDialogMaximized` 同模式，写入 `workbench` 对应字段即可。

### 七、迁移步骤（按文件顺序）

1. **state-impl.ts / types.ts** — 扩展 `WorkbenchState` 字段，新增 `settingsDialogMaximized`、各窗口 offset 字段
2. **storage-hook.ts** — 归一化新字段
3. **action-impl.ts / app-host.ts** — 追加 `toggleSettingsDialogMaximized`、`setHelpDialogOffset`、`setSettingsDialogOffset`
4. **新建 `dialog-shell.tsx`** — 从 help-dialog.tsx 提取通用壳层
5. **styles.css** — 类名从 `help-dialog-*` 迁移到 `dialog-shell-*`
6. **重构 help-dialog.tsx** — 变成薄壳 + 内容子组件
7. **重构 settings-dialog.tsx** — 变成薄壳 + 内容子组件
8. **workbench-app.tsx** — 更新两处调用（props 变化）
9. **测试** — 将拖拽/最大化测试迁到 DialogShell 测试；帮助面板内容测试、设置面板内容测试各自保留

---

如果你确认这个方向，我下一步就开始落地代码。