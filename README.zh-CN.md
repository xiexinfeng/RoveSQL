# RoveSQL

[首页 / Home](README.md) · [English](README.en.md) · [功能说明](功能说明.md) · [更新日志](CHANGELOG.md) · [下载](downloads/)

> 跨平台数据库管理桌面工具 · 当前版本 **v1.0.2**（2026-12-26）

## 产品简介

RoveSQL 是一款面向研发、运维与数据人员的跨平台数据库管理桌面工具，将连接管理、对象浏览、SQL 编写、数据编辑、表结构设计、导入导出、数据迁移、结构/数据对比与定时备份整合在同一界面中完成。

- **一个安装包，9 大引擎**：SQLite、MySQL / MariaDB、PostgreSQL、SQL Server、Oracle、MongoDB、Redis、ClickHouse、Snowflake
- **66 个连接预设**：覆盖主流引擎、阿里云 RDS / PolarDB、华为云 GaussDB / openGauss / DDS、腾讯云、达梦、人大金仓 KingbaseES、OceanBase、TiDB、AWS RDS / Aurora / Redshift、Azure SQL、MongoDB Atlas 等；其中 14 个协议兼容条目带有专属标识
- **8 种界面语言**：简体中文、繁体中文、English、日本語、한국어、Русский、Español、Português (Brasil)
- **内置示例库**：`RoveSQL Demo` 示例数据库，装好即可零配置体验全部功能

## 主要功能

| 模块 | 能力 |
| --- | --- |
| 连接管理 | 连接测试与健康面板、URI 新建、SSL/TLS、SSH 隧道、HTTP 代理、连接模板库、分组与颜色标签、Navicat / DBeaver / DataGrip 配置导入、脱敏导出 |
| 对象浏览 | 懒加载对象树、数据库/对象管理、视图/存储过程/函数/触发器/序列/用户等 DDL 浏览与编辑、MongoDB 集合索引管理、会话恢复与命名工作区 |
| SQL 编辑器 | Monaco 语法高亮、元数据智能补全、光标/选中/全部执行、执行计划可视化、执行历史与多级 SQL 片段、显式事务、本地 `.sql` 文件、危险 SQL 二次确认 |
| 表数据 | 服务端分页与多列排序、多条件筛选与布局方案、双击单元格编辑与批量赋值、Excel/CSV 粘贴新增、Blob 双视图预览、统计条与分组聚合、多格式复制 |
| 表结构设计 | 可视化字段/主键/索引/注释编辑、实时 DDL 预览、按数据库方言自动适配能力 |
| 导入导出与迁移 | CSV / JSON / SQL / Markdown / XLSX 导出、SQL 转储、导入预览与类型推断、跨引擎数据传输（类型映射 + 前置校验 + 行数校验）、后台任务中心 |
| 对比与运维 | 结构对比与数据对比及同步脚本、定时备份（SQL / CSV / JSON）与备份浏览器、用户权限管理、SQL 审核报表、会话/参数/日志运维面板、Redis 内存与慢查询诊断 |
| 辅助体验 | 命令面板（`Ctrl+K`）、快速打开（`Ctrl+P`）、库内查找、ER 模型（SVG / PDF / Mermaid / Markdown / HTML）、自定义快捷键、断连自动重连、自动更新、诊断信息导出 |

完整清单见 [功能说明.md](功能说明.md)。

## 下载与安装

当前最新版本 **v1.0.2**，Windows x64 安装程序位于 [`downloads/`](downloads/)：

| 文件 | 平台 | 大小 | 说明 |
| --- | --- | --- | --- |
| [`RoveSQL Setup 1.0.2.exe`](downloads/RoveSQL%20Setup%201.0.2.exe) | Windows x64 | 79.8 MB | NSIS 安装程序 |
| [`latest.yml`](downloads/latest.yml) | — | 342 B | 应用内自动更新元数据 |

- 官网与在线下载：<https://rovesql.yunchencloud.cn/>
- 自动更新源：`https://rovesql.yunchencloud.cn/download/`（也可通过 `ROVESQL_UPDATE_URL` 在运行时覆盖）
- macOS 与 Linux 构建目标已在 `electron-builder.yml` 中配置，尚未发布安装包

## 授权说明

首次安装提供 **30 天免费试用**，无需激活即可体验全部功能；试用期结束后需输入与本机识别码绑定的注册码激活，未激活时仅开放帮助、语言与关于菜单。

源码仓库遵循 `LICENSE` 中的 Apache License 2.0；桌面应用的商业授权与激活规则以上述说明为准。

## 文档

- [功能说明.md](功能说明.md) — 完整功能说明（v1.0.2）
- [CHANGELOG.md](CHANGELOG.md) — 中英双语更新日志
- [README.en.md](README.en.md) — English overview
- [FEATURES.md](FEATURES.md) — Full feature specification (English)
- [downloads/README.md](downloads/README.md) — 安装包与自动更新说明

## 联系

武汉云晨科技有限公司 · 谢经理 · 微信 / 电话：`13476865273` · 邮箱：`415842893@qq.com`
