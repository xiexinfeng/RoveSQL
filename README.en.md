# RoveSQL

[Home](README.md) · [简体中文](README.zh-CN.md) · [Features](FEATURES.md) · [Changelog](CHANGELOG.md) · [Downloads](downloads/)

> Cross-platform desktop database management tool · Current version **v1.0.2** (2026-12-26)

## Overview

RoveSQL is a desktop database management tool for developers, DBAs, and data teams. It brings connection management, object browsing, SQL authoring, data editing, visual table design, import/export, data migration, schema & data comparison, and scheduled backups into one interface.

- **One installer, 9 engines**: SQLite, MySQL / MariaDB, PostgreSQL, SQL Server, Oracle, MongoDB, Redis, ClickHouse, Snowflake
- **66 connection presets**: covering mainstream engines, Alibaba Cloud RDS / PolarDB, Huawei Cloud GaussDB / openGauss / DDS, Tencent Cloud, Dameng, KingbaseES, OceanBase, TiDB, AWS RDS / Aurora / Redshift, Azure SQL, MongoDB Atlas, and more; 14 protocol-compatible presets carry a dedicated badge
- **8 UI languages**: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Russian, Spanish, Portuguese (Brasil)
- **Built-in demo database**: `RoveSQL Demo` with sample tables and data, ready to explore with zero configuration

## Key features

| Area | Capabilities |
| --- | --- |
| Connections | Connectivity testing & health panel, URI-based creation, SSL/TLS, SSH tunnels, HTTP proxy, connection template library, groups and color tags, Navicat / DBeaver / DataGrip import, redacted sharing export |
| Object browsing | Lazy-loaded object tree, database/object management, DDL viewing and editing for views, procedures, functions, triggers, sequences, users, MongoDB collection index management, session restore and named workspaces |
| SQL editor | Monaco highlighting, metadata-aware autocomplete, execute current/selected/all statements, visual explain plans, execution history and nested snippet folders, explicit transactions, local `.sql` files, dangerous SQL confirmation |
| Table data | Server-side paging and multi-column sorting, multi-condition filters and saved layouts, inline cell editing and batch fill, paste rows from Excel/CSV, Blob dual-view preview, column statistics and grouped aggregation, multi-format copy |
| Table designer | Visual columns, primary keys, indexes and comments, live DDL preview, dialect-aware capability adaptation |
| Import / export & migration | CSV / JSON / SQL / Markdown / XLSX export, SQL dumps, import preview with type inference, cross-engine data transfer (type mapping + preflight checks + row count verification), background task center |
| Comparison & DBA tools | Schema and data diff with sync scripts, scheduled backups (SQL / CSV / JSON) and backup browser, user & privilege management, SQL audit reports, sessions/parameters/logs panel, Redis memory and slow-query diagnostics |
| Productivity | Command palette (`Ctrl+K`), quick open (`Ctrl+P`), database-wide search, ER diagrams (SVG / PDF / Mermaid / Markdown / HTML), customizable keybindings, automatic reconnect, auto-update, diagnostic export |

See [FEATURES.md](FEATURES.md) for the complete specification.

## Download & install

The latest release is **v1.0.2**. Windows x64 installer is available in [`downloads/`](downloads/):

| File | Platform | Size | Description |
| --- | --- | --- | --- |
| [`RoveSQL Setup 1.0.2.exe`](downloads/RoveSQL%20Setup%201.0.2.exe) | Windows x64 | 79.8 MB | NSIS installer |
| [`latest.yml`](downloads/latest.yml) | — | 342 B | In-app auto-update manifest |

- Website & online download: <https://rovesql.yunchencloud.cn/>
- Update feed: `https://rovesql.yunchencloud.cn/download/` (override at runtime with `ROVESQL_UPDATE_URL`)
- macOS and Linux targets are configured in `electron-builder.yml` but not yet published

## Licensing

The first install includes a **30-day free trial** with full feature access. After the trial, activation with a machine-bound license key is required; without activation, only Help, Language, and About menus are available.

The repository includes an Apache License 2.0 `LICENSE` file; commercial activation terms for the desktop application follow the policy above.

## Documentation

- [FEATURES.md](FEATURES.md) — Complete feature specification (English)
- [功能说明.md](功能说明.md) — Complete feature specification (Chinese)
- [CHANGELOG.md](CHANGELOG.md) — Bilingual release notes
- [README.zh-CN.md](README.zh-CN.md) — Chinese overview
- [downloads/README.md](downloads/README.md) — Installer and auto-update notes

## Contact

Wuhan Yunchen Technology Co., Ltd. · Manager Xie · WeChat / Phone: `13476865273` · Email: `415842893@qq.com`
