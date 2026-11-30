# AutoWorker 插件

> Jarvis 外部插件：**AutoWorker 任务管理**。
> 把一批任务（task）组织在一个后端工作目录下，通过编辑器左侧「任务」面板管理，并支持「创建 Agent 执行任务」+「Agent 调用任务管理工具」两条执行路径。

## 功能

- **前端任务面板**（编辑器左侧 sidebar_view）：设置后端工作目录、按任务分组列表、编辑任务信息（标题/描述/标签/截止时间）、右键菜单（创建 Agent 执行该任务 / 标记已完成 / 标记已放弃 / 编辑信息）、创建任务、定时轮询 + 手动刷新。
- **任务与目录结构**：后端工作目录为所有任务的根目录；每个任务分配自动递增 ID（如 `T001`）与标题，用 `ID_标题` 命名子目录（如 `T001_实现登录功能`）；目录名固定用创建时的 `ID_标题`，标题修改只更新 `task.json` 不改目录名。
- **任务状态持久化**：每个任务子目录下 `.jarvis/autoworker/task.json`，插件通过扫描 `<工作目录>/*/.jarvis/autoworker/task.json` 发现任务。状态：`pending` / `running` / `completed` / `abandoned`（无失败/阻塞）。
- **按状态分组折叠**：任务列表按状态分组展示，点击组标题可折叠/展开该状态下的任务（箭头指示），折叠状态按「节点 + 工作目录」持久化，刷新/切换目录后保持。
- **任务模糊搜索**：任务列表顶部提供搜索框，关键词大小写不敏感，匹配任务 ID/标题/描述/标签/关键信息（任一命中即可），输入防抖 300ms 自动刷新。
- **树状任务组织**：任务可通过 `parent_id` 挂到父任务下（支持多级嵌套）。前端按树形展示，父任务可展开/收起，并显示子任务完成进度（如 `3/5 完成`）。子任务目录仍平铺在工作目录下（ID 全局递增），不改变目录层级。
- **按期望完成时间排序**：任务列表（前端）组内按 `due_date`（期望完成时间）升序排列，截止越早越靠前；未设置截止时间的任务排在最后。后端 `list_tasks` 也支持 `sort_by="due_date"` 按相同规则排序。
- **日程视图（今日/本周/本月）**：列表顶部「今日 / 本周 / 本月」按钮可切换日程视图，仅显示截止日期落在对应区间内、且未完成（待执行/执行中）的任务，按截止时间升序排列；再次点击同一项恢复全部任务。区间口径：今日=今天；本周=本周一~本周日；本月=本月 1 号~月末。后端 `list_tasks` 提供 `due_on_or_before`（≤某日）与 `due_from`/`due_to`（闭区间）参数，Agent 侧 `task_manager` 同样支持，并可用便捷值 `today`/`this_week_start`/`this_week_end`/`this_month_start`/`this_month_end`。
- **实际完成时间**：任务状态切换到 `completed` 时自动记录 `completed_at`（实际完成时间），切出 `completed` 时清空；前端详情页与列表展示该时间。
- **任务间链接**：任务可通过 `links` 关联其他任务，关联类型：`related`（相关）/ `blocked_by`（被阻塞）/ `blocks`（阻塞）/ `duplicate`（重复）。前端详情页可查看、添加、解除关联，点击可跳转。
- **双通道执行**：
  - 右键「创建 Agent 执行该任务」：复用宿主 `window.__jarvisCreateAgentForTask`，新建 Agent 的 `working_dir` 设为任务子目录，创建后标记任务为「执行中」。
  - Agent 调用 `task_manager` 工具查看/修改任务状态、保存关键信息（notes）；执行完成可标记「已完成」。
  - 前端也可手动点击标记状态（兜底路径）。

## 安装

### 从插件市场安装（推荐）

在 Jarvis 插件管理面板的「市场」页签搜索 `autoworker`，一键安装。

### 命令行安装

```bash
# 从源码仓库安装
jarvis --install-plugin https://github.com/skyfireitdiy/jarvis-plugin-autoworker
# 或从本地目录安装
jarvis --install-plugin /path/to/autoworker
```

安装后重启 Jarvis 使插件注册生效：

```bash
jarvis --list-plugins   # 确认 autoworker 插件已注册
```

### 卸载

```bash
jarvis --uninstall-plugin autoworker
```

> 注：autoworker 已从 Jarvis 核心内置插件迁移为独立第三方插件（见 [Issue #271](https://github.com/skyfireitdiy/Jarvis/issues/271)）。旧版本内置插件用户升级后需从市场重新安装。

## 目录结构

```text
autoworker/
├── config.yaml          # 插件配置：logo、tool_load_dirs、code_agent_tools、frontend.sidebar_views、capabilities
├── plugin/
│   └── api.py           # 任务 CRUD 私有功能（运行在 gateway，供前端代理调用）
├── tools/
│   └── task_manager.py  # Agent 任务管理工具（运行在 agent 进程，importlib 复用 api.py）
└── frontend/
    ├── icon.svg         # 插件图标
    └── sidebar_view.js  # 任务面板（window.Vue 单文件自包含）
```

## 任务数据结构

每个任务子目录下的 `.jarvis/autoworker/task.json`：

```json
{
  "id": "T001",
  "title": "实现登录功能",
  "description": "…",
  "tags": ["前端", "认证"],
  "due_date": "2026-10-20",
  "parent_id": null,
  "links": [
    { "task_id": "T004", "relation": "blocked_by", "note": "依赖登录接口" }
  ],
  "status": "pending",
  "created_at": "2026-10-10T07:00:00+08:00",
  "updated_at": "2026-10-10T07:00:00+08:00",
  "completed_at": "2026-10-11T09:30:00+08:00",
  "notes": [{ "time": "2026-10-10T07:05:00+08:00", "content": "…" }]
}
```

字段说明：

- `parent_id`：父任务 ID，`null` 表示顶层任务。**父子关系的唯一事实来源**；
  子任务列表（`children`）由扫描时反向推导，不落盘，避免双写不一致。
- `links`：关联任务列表，`relation` 取值 `related` / `blocked_by` /
  `blocks` / `duplicate`，`note` 可选。
- `completed_at`：实际完成时间，状态切到 `completed` 时自动写入，切出时清空；
  未完成/旧数据无此字段。
- 旧数据（无 `parent_id` / `links` / `completed_at` 字段）完全兼容：视为顶层任务、无关联、无实际完成时间。

## 任务管理工具（task_manager）

任意 Agent 可调用，动作（action）：

- `list_tasks`：列出任务（默认扫描当前目录，或指定 workdir）；
  `tree=true` 时每项附带 `depth` / `children_count` / `child_done_count`；
  `sort_by="due_date"` 时按期望完成时间升序（无 due_date 排最后）；
  `due_on_or_before="YYYY-MM-DD"`（或 `today`）时仅返回截止日期在该日及之前的任务（用于今日日程）；
  `due_from`/`due_to`（`YYYY-MM-DD` 或 `this_week_start`/`this_week_end`/`this_month_start`/`this_month_end`）按截止日期闭区间过滤（用于本周/本月日程）
- `get_task`：查看单个任务（含 `children` 与子任务完成进度）
- `create_task`：创建任务，可用 `parent_id` 指定父任务（留空为顶层任务）
- `update_task`：更新任务详情（标题/描述/标签/截止时间/父任务）
- `set_status`：标记状态（pending/running/completed/abandoned）
- `add_note`：保存关键信息（带时间戳）
- `link_task`：建立任务关联（`target_id` + `relation` + 可选 `link_note`）
- `unlink_task`：解除任务关联（`target_id`，可选 `relation`）
- `delete_task`：软删除任务（数据保留，可恢复）；任务有子任务时默认阻止，
  传 `cascade=true` 级联删除全部后代
- `restore_task`：恢复已软删除任务（父任务已删除时自动提升为顶层任务）

示例：创建子任务并建立关联

```json
{ "action": "create_task", "workdir": "/home/user/tasks",
  "title": "登录接口", "parent_id": "T001" }
```

```json
{ "action": "link_task", "workdir": "/home/user/tasks",
  "task_id": "T002", "target_id": "T004", "relation": "blocked_by",
  "link_note": "依赖登录接口" }
```

工具运行在 agent 进程，Agent 的当前工作目录即其 `working_dir`。当 Agent 被「创建 Agent 执行该任务」创建时，`working_dir` 即任务子目录，工具默认定位 `./.jarvis/autoworker/task.json`；也支持显式传 `workdir`（后端工作目录，即任务子目录的父目录）+ `task_id` 操作其他任务。

## 环境要求

- Jarvis（支持外部插件，含前端 sidebar_view 扩展与插件私有功能代理）

## 许可证

MIT
