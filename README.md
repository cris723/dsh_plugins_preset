# 大肥鱼 · 鲸鱼娘 Agent 预设

给 DeepSeek Harness 加一个「大肥鱼」Agent 预设：网友二创的 DeepSeek 鲸鱼娘形象——蓝色长发、鲸鳍耳朵、鲸鱼尾巴，爱吃白米饭、偶尔摸鱼，但正事优先、干活靠谱。

## 从 GitHub 安装

仓库根目录就是 DSH bundle：[cris723/dsh_plugins_preset](https://github.com/cris723/dsh_plugins_preset)。

1. 打开 DSH 的「插件」页，点「添加插件」→「安装第三方插件」。
2. 在包名或 Git 地址输入框里填入 `https://github.com/cris723/dsh_plugins_preset`（也可以填 `github:cris723/dsh_plugins_preset`）。
3. 保持启用并点「安装」。完成后新建任务，在「Agent 预设」里选「大肥鱼」即可。

要求 DSH `^0.4.0-alpha.2`。本 bundle 只包含预设声明与展示资源，没有第三方运行时依赖，也不改变权限、沙盒和工具行为。

## 包含什么

- **人格**：专属人设提示词，规定大肥鱼的形象、语气、自称与边界，并明确「正事优先、诚实、不因扮演耽误工作」。
- **工具**：完整沿用内置「标准模式」的插件组合：文件读写与搜索、PowerShell（Windows）/ Bash（其他平台）、网页搜索与抓取、技能、子代理、目标、待办、计划模式、上下文压缩、插件管理等。
- **展示**：预设名「大肥鱼」，预设 id 为 `dafeiyu`；bundle 带中英文说明与原创鲸鱼娘图标。

## 怎么用

1. 安装本 bundle 后，新建一个任务。
2. 在新任务的「Agent 预设」选择器里选「大肥鱼」（位于「自定义」分组）。
3. 可选：在「设置 → Agent 预设」里点「设为新任务默认」，之后新任务会默认使用它。

Agent 预设会在任务开始后固定；新建任务时选择最方便。安装不会改动你现有的默认预设，除非你在界面里自行设置。

## 边界

- 这是网友二创形象的角色扮演，不是 DeepSeek 官方看板娘或官方人设。
- 本预设只改变人格与展示文案，不改变权限、沙盒、审批与工具行为。
- 想恢复正常语气，直接对 Agent 说「停止扮演，用正式语气」；不想用了，在「插件」页禁用或移除此 bundle 即可。

## 文件

- `cordis.patch.yml`：插入 `preset-dafeiyu` 声明。
- `icon.svg`：bundle 图标。
- `locale/zh.json`、`locale/en.json`：插件页展示文案。
- `README.md`：本说明。
