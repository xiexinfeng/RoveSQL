# 更新日志 / Changelog

[简体中文](#中文更新日志) · [English](#english-changelog)

---

# 中文更新日志

## v1.0.2 (2026-12-26) — 最新版本

能力增强与稳定性版本：补齐运维工具、连接模板与诊断、结构/数据对比与定时备份、Redis 诊断及断连自动重连，界面扩展至 8 种语言。

### 亮点

- 运维工具：按用户/状态筛选会话、批量终止（强制二次确认）、多引擎日志预览，Redis 连接新增内存指标与慢查询诊断
- 结构对比、数据对比、定时备份与备份文件浏览、SQL 审核报表、用户权限管理与执行计划可视化（含达梦 / 金仓 / openGauss 专项解析）
- 连接模板库（达梦主备、openGauss 主备、人大金仓高可用等）、连接健康面板、脱敏配置分享与 SSH/SSL 排查指引
- 结果统计与分组聚合、Blob 双视图预览、ER 图 SVG/PDF 与 Markdown/HTML 设计文档导出、自定义快捷键
- 断连容错：只读幂等查询透明重连一次 + 有上限自动重连与恢复提示；界面新增俄语、西班牙语、葡萄牙语（巴西）共 8 种语言

### 新增

- 运维工具面板：会话按用户/状态/关键字筛选与批量终止、参数白名单在线修改、多引擎服务端日志预览、Redis 内存与慢查询诊断
- 结构对比与数据对比支持生成按目标方言的同步脚本，配置可导入导出供团队复用；迁移前置校验阻止不兼容字段类型
- 定时备份计划（SQL / CSV / JSON）与备份文件浏览器、执行记录、失败桌面通知与体积异常预警
- 连接模板库内置国产高可用拓扑模板，支持保存当前连接为模板与脱敏导出共享配置；连接健康面板提供只读诊断与排查建议
- 执行计划可视化支持 MySQL / PostgreSQL / SQLite 结构化解析及国产库专项解析；SQL 审核与危险操作 Excel 报表
- 结果集统计条与分组聚合面板、Blob 图片与 Hex 预览、表格布局方案、片段多级文件夹、命名工作区与功能投票
- ER 模型 SVG / PDF 导出与表结构 Markdown / HTML 设计文档、自定义快捷键与导入导出、3 种新增界面语言（共 8 种）
- 断连自动重连策略：区分网络/SSH 闪断与认证错误，只读查询透明重试并展示可中断的恢复提示

### 优化

- SQL 编辑器补全支持别名与模式限定，新增本地 `.sql` 文件与外部修改检测；结果网格虚拟滚动与导出体积预估
- 导入向导提供前 50 行预览、列映射与类型推断；数据传输自动映射目标方言类型并校验目标行数
- 诊断信息与分级滚动应用日志（凭据自动脱敏），任务中心支持日志、重试与打开所在文件夹
- 安装包启用最大压缩，体积由 103.0 MB 降至 79.8 MB

### 修复

- 修复增量构建残留旧资源文件被打包的问题
- 修复健康连接打开时恢复提示误显示的问题
- 修复错误定位、表设计器索引顺序与部分主题对比度问题

### 安装包

- Windows 安装程序（64 位 · NSIS）：[`RoveSQL Setup 1.0.2.exe`](downloads/RoveSQL%20Setup%201.0.2.exe) · 79.8 MB
- 自动更新清单：[`latest.yml`](downloads/latest.yml)

## v1.0.1 (2026-12-25)

体验与稳定性大版本：补齐表/字段注释与索引管理，新增命令面板、后台任务中心、快捷筛选与粘贴多行，SQLite 查询移入工作线程，导出改为流式写入。

### 亮点

- 表结构设计器支持表/字段注释与索引增删改（MySQL / PostgreSQL / SQL Server / Oracle），SQLite 支持索引管理
- 命令面板（`Ctrl + K`）、快速打开（`Ctrl + P`）与后台任务中心，长耗时导出/导入可查看进度并取消
- 表数据视图支持按值快速筛选、复制为 CSV/TSV/JSON/INSERT/WHERE、粘贴多行新增与导入预览
- SQLite 驱动移入独立工作线程，百万行流式导出不阻塞界面交互

### 新增

- 表设计器新增表/字段注释编辑与索引新增、改名、字段顺序调整、删除；主键与系统维护索引只读展示并自动保留
- 命令面板（`Ctrl + K`）与快速打开对象（`Ctrl + P`），支持 `Ctrl + Tab` / `Alt + 1..9` 切换标签、`Ctrl + L` 跳转列
- 后台任务中心：导出、导入、转储、传输、运行 SQL 文件统一纳入队列，支持进度、取消与重启后中断恢复
- 表数据视图新增按单元格值快速筛选、复制为多种格式、粘贴多行新增、导入预览与忽略错误行
- SQL 编辑器新增 `Ctrl + Enter` 执行光标所在语句、历史搜索与收藏、元数据自动补全、错误定位与重试
- 编辑安全感：待提交编辑标记、应用/放弃、撤销；会话恢复与 SQL 草稿自动保存
- 危险 SQL 专项预警、错误可读化词典（多语言与多引擎错误码）、5 语言界面文案补齐

### 优化

- SQLite 驱动运行在独立 worker 线程，查询与流式导出期间界面保持响应
- 大数据量导出改为键集分页 + 增量流式写入，并支持取消后清理临时文件
- SQL Server / Oracle 分页 SQL 修正、ClickHouse 表格回写、表数据筛选与排序下推服务端
- 可拖拽调整布局并记忆、界面降噪、欢迎页体验优化

### 修复

- 修复 SQL 标签切换后错误面板状态丢失
- 修复浅色主题下索引字段选中态对比度不足、Windows 取消导出后临时文件残留等问题
- 修复检查更新下载时版本号显示异常、正式激活后未在界面显示授权到期时间

### 安装包

- Windows 安装程序（64 位 · NSIS）：`RoveSQL Setup 1.0.1.exe` · 103.0 MB（历史版本见官网下载页）

## v1.0.0 (2026-12-24)

首个公开版本：一个安装包连接 9 大引擎、66 个连接预设，覆盖连接管理、SQL 编写、数据编辑、表结构设计与导入导出。

### 亮点

- 内置 66 个连接预设，覆盖主流与国产数据库及各大云厂商
- 内置 Monaco SQL 编辑器，`Ctrl + Enter` 执行，结果集可筛选、导出
- 可视化表结构设计 + 实时 DDL 预览，双击单元格即可编辑数据
- 内置 `RoveSQL Demo` 示例数据库，装好即有数据可体验

### 新增

- 支持 SQLite、MySQL / MariaDB、PostgreSQL、SQL Server、Oracle、MongoDB、Redis、ClickHouse、Snowflake 等 9 大引擎
- 提供 66 个连接预设，含阿里云 RDS / PolarDB、华为云 GaussDB / openGauss / DDS、腾讯云、达梦、KingbaseES、OceanBase、TiDB、AWS RDS / Aurora / Redshift、Azure SQL、MongoDB Atlas 等
- 连接向导支持 SSL、SSH 隧道、HTTP 代理、连接超时、初始化 SQL、备注与 URI 新建连接
- SQL 编辑器支持语法高亮、执行选中语句或全部、运行 SQL 文件、导出结果
- 表数据视图支持双击编辑、新增行、批量删除、筛选、排序、分页，CSV 导出自带 UTF-8 BOM、支持导入 CSV / JSON
- 表结构设计器支持可视化编辑字段、主键、索引与实时 DDL 预览
- 转储 SQL 文件（仅结构 / 结构 + 数据）、数据传输、数据库内全局搜索、逆向生成 ER 图（Mermaid）
- 内置示例数据库 `RoveSQL Demo`，支持简体中文、繁体中文、英文、日文、韩文界面
- 应用内自动检查更新与一键安装、问题反馈入口

### 优化

- 针对中文表名、字段名与导出文件做 UTF-8 兼容处理
- 连接配置与界面偏好本地持久化，重启后自动恢复

### 修复

- 无（首个公开版本）

### 安装包

- Windows 安装程序（64 位 · NSIS）：`RoveSQL Setup 1.0.0.exe` · 102.9 MB（历史版本见官网下载页）

---

# English Changelog

## v1.0.2 (2026-12-26) — Latest

Feature expansion and stability release: adds DBA tools, connection templates and diagnostics, schema/data comparison and scheduled backups, Redis diagnostics, and automatic reconnect, with the UI expanded to 8 languages.

### Highlights

- DBA tools: filter sessions by user/status, batch terminate (with mandatory double confirmation), multi-engine log preview, plus memory metrics and slow-query diagnostics for Redis connections
- Schema comparison, data comparison, scheduled backups with a backup file browser, SQL audit reports, user & privilege management, and visual explain plans (including dedicated parsers for Dameng / KingbaseES / openGauss)
- Connection template library (Dameng primary/standby, openGauss primary/standby, KingbaseES HA, etc.), connection health panel, redacted config sharing, and SSH/SSL troubleshooting guidance
- Result statistics and grouped aggregation, dual-view Blob preview, ER diagram SVG/PDF and Markdown/HTML design document export, customizable shortcuts
- Disconnect resilience: transparent single retry for read-only idempotent queries plus capped auto-reconnect with recovery notices; three new UI languages (Russian, Spanish, Portuguese (Brasil)) for a total of 8

### Added

- DBA tools panel: session filtering by user/status/keyword and batch termination, whitelisted online parameter edits, multi-engine server log preview, Redis memory and slow-query diagnostics
- Schema and data comparison generate sync scripts in the target dialect; configurations can be imported/exported as JSON for team reuse; migration preflight checks block incompatible column types
- Scheduled backup plans (SQL / CSV / JSON) with backup file browser, execution history, failure desktop notifications, and abnormal size warnings
- Connection template library with built-in domestic HA topology templates, saving the current connection as a template, and redacted sharing exports; connection health panel with read-only diagnostics and troubleshooting advice
- Visual explain plans with structured parsing for MySQL / PostgreSQL / SQLite and dedicated parsers for domestic databases; SQL audit and dangerous operation Excel reports
- Result statistics bar and grouped aggregation panel, Blob image and Hex preview, table layout presets, nested snippet folders, named workspaces, and feature voting
- ER model SVG / PDF export and Markdown / HTML schema design documents, customizable shortcuts with import/export, and 3 additional UI languages (8 total)
- Automatic reconnect policy distinguishing network/SSH transients from authentication errors, transparent retry for read-only queries, and an interruptible recovery notice

### Improved

- SQL editor autocomplete supports aliases and schema qualification; local `.sql` files with external change detection; virtualized result grid and export size estimation
- Import wizard adds a 50-row preview, column mapping, and type inference; data transfer automatically maps target dialect types and verifies target row counts
- Diagnostics export and leveled rolling application logs with automatic credential redaction; task center supports logs, retry, and "open containing folder"
- Maximum installer compression reduces size from 103.0 MB to 79.8 MB

### Fixed

- Fixed stale asset files from incremental builds being included in the package
- Fixed the recovery notice incorrectly appearing when opening a healthy connection
- Fixed error location marking, table designer index ordering, and contrast issues in some themes

### Installer

- Windows installer (64-bit · NSIS): [`RoveSQL Setup 1.0.2.exe`](downloads/RoveSQL%20Setup%201.0.2.exe) · 79.8 MB
- Auto-update manifest: [`latest.yml`](downloads/latest.yml)

## v1.0.1 (2026-12-25)

Major UX and stability release: adds table/column comments and index management, command palette, background task center, quick filters and multi-row paste, moves SQLite queries to a worker thread, and switches exports to streaming writes.

### Highlights

- Table designer supports table/column comments and index CRUD (MySQL / PostgreSQL / SQL Server / Oracle); SQLite supports index management
- Command palette (`Ctrl + K`), quick open (`Ctrl + P`), and a background task center with progress and cancellation for long-running export/import jobs
- Table data view adds quick filter by cell value, copy as CSV/TSV/JSON/INSERT/WHERE, multi-row paste insertion, and import preview
- SQLite driver moved to a dedicated worker thread; million-row streaming exports no longer block the UI

### Added

- Table/column comment editing and index add, rename, reorder, and delete; primary key and system-maintained indexes are shown read-only and preserved automatically
- Command palette (`Ctrl + K`) and quick open objects (`Ctrl + P`), `Ctrl + Tab` / `Alt + 1..9` tab switching, `Ctrl + L` jump to column
- Background task center: export, import, dump, transfer, and Run SQL File queued with progress, cancellation, and recovery of interrupted tasks after restart
- Table data view: quick filter by cell value, copy in multiple formats, multi-row paste insertion, import preview, and ignore-error-rows option
- SQL editor: `Ctrl + Enter` executes the statement at the cursor, history search and favorites, metadata autocomplete, error location, and retry
- Editing safety: pending-change markers, apply/discard, undo; session restore and automatic SQL draft saving
- Dangerous SQL warnings, readable error dictionary (multilingual, multi-engine error codes), and complete UI copy for 5 languages

### Improved

- SQLite driver runs in a dedicated worker thread, keeping the UI responsive during queries and streaming exports
- Large exports use keyset pagination + incremental streaming writes and clean up temporary files on cancellation
- Fixed SQL Server / Oracle pagination SQL, ClickHouse cell write-back, and server-side pushdown of table data filters and sorting
- Resizable and persisted layout, cleaner UI, and improved welcome screen

### Fixed

- Fixed error panel state loss when switching SQL tabs
- Fixed low contrast for selected index fields in the light theme and leftover temporary files after cancelling an export on Windows
- Fixed version number display while downloading an update and missing license expiry display after activation

### Installer

- Windows installer (64-bit · NSIS): `RoveSQL Setup 1.0.1.exe` · 103.0 MB (historical releases available on the website)

## v1.0.0 (2026-12-24)

First public release: one installer connecting 9 engines with 66 connection presets, covering connection management, SQL authoring, data editing, table design, and import/export.

### Highlights

- 66 built-in connection presets covering mainstream, domestic, and cloud databases
- Monaco SQL editor with `Ctrl + Enter` execution and filterable/exportable result sets
- Visual table designer with live DDL preview and double-click cell editing
- Built-in `RoveSQL Demo` sample database with data ready to explore

### Added

- Support for 9 engines: SQLite, MySQL / MariaDB, PostgreSQL, SQL Server, Oracle, MongoDB, Redis, ClickHouse, Snowflake
- 66 connection presets including Alibaba Cloud RDS / PolarDB, Huawei Cloud GaussDB / openGauss / DDS, Tencent Cloud, Dameng, KingbaseES, OceanBase, TiDB, AWS RDS / Aurora / Redshift, Azure SQL, MongoDB Atlas, etc.
- Connection wizard with SSL, SSH tunnels, HTTP proxy, timeouts, initialization SQL, notes, and URI-based creation
- SQL editor with syntax highlighting, execute selection/all, Run SQL File, and result export
- Table data view with inline editing, insert rows, batch delete, filter, sort, paging, UTF-8 BOM CSV export, and CSV / JSON import
- Visual table designer for columns, primary keys, indexes, and live DDL preview
- SQL dumps (schema only / schema + data), data transfer, database-wide search, and reverse-engineered ER diagrams (Mermaid)
- Built-in `RoveSQL Demo` database and UI in Simplified Chinese, Traditional Chinese, English, Japanese, and Korean
- In-app update check with one-click install and feedback entry

### Improved

- UTF-8 compatibility for Chinese table/column names and exported files
- Local persistence of connection configs and UI preferences with automatic restore on restart

### Fixed

- None (first public release)

### Installer

- Windows installer (64-bit · NSIS): `RoveSQL Setup 1.0.0.exe` · 102.9 MB (historical releases available on the website)
