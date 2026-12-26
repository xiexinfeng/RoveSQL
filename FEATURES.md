# RoveSQL Features

> Version: v1.0.2 · Cross-platform database management desktop application (built on Electron)
> 中文版：[功能说明.md](功能说明.md)

## 1. Product overview

RoveSQL is a desktop database management tool for developers, operations engineers, and data teams. Connection management, object browsing, SQL authoring, data editing, visual table design, import/export, data migration, schema/data comparison, and scheduled backups are all available in one interface.

- **One installer, 9 engines**: SQLite, MySQL / MariaDB, PostgreSQL, SQL Server, Oracle, MongoDB, Redis, ClickHouse, Snowflake.
- **66 connection presets**: covering mainstream engines, Chinese cloud databases, domestic databases, and overseas cloud providers; selecting a preset fills in default ports and parameters. 14 protocol-compatible presets are tagged with a "Protocol Compatible" badge to distinguish them from native drivers.
- **Platform availability**: Windows / macOS positioning (the Linux build is not yet delivered; only the Windows installer is currently published).
- **Multilingual UI**: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Russian, Spanish, Portuguese (Brasil); switchable at any time.
- **Licensing**: a 30-day free trial on first install with full feature access; after the trial, a license key bound to the machine ID is required for activation. Without activation, only Help, Language, and About menus are available.

---

## 2. Database connection management

| Feature | Description |
| --- | --- |
| 66 connection presets | Grouped by engine and vendor, including Alibaba Cloud RDS / PolarDB, Huawei Cloud GaussDB / openGauss / DDS, Tencent Cloud, Dameng, KingbaseES, OceanBase, TiDB, IvorySQL, AWS RDS / Aurora / Redshift, Azure SQL, Google Cloud SQL, MongoDB Atlas, etc.; 14 protocol-compatible presets have dedicated badges and hints |
| Connection test | Verify connectivity before saving; returns server version and round-trip latency (ms) |
| Connection health panel | Read-only queries for server version, charset, active sessions, slow-query settings, and driver version; warnings for non-UTF charsets or high session counts; refreshable |
| Failure diagnostics | Actionable troubleshooting steps for SSH private key permissions, SSL/TLS certificates, timeouts, Oracle ORA error codes, Dameng error codes, and network errors |
| Create from URI | Paste a URI (`mysql://`, `postgres://`, `redis://`, `sqlite://`, etc.) to parse and create a connection automatically |
| Security & tunnels | SSL/TLS (client key/certificate, CA certificate, verification toggle), SSH tunnel (password/private key), HTTP tunnel, and HTTP proxy |
| Advanced options | Connect/read/write timeouts, compression, auto-connect, named pipes, pool size, initialization SQL, client encoding, keep-alive, encryption, and certificate trust |
| Engine-specific settings | Redis standalone / cluster / sentinel; Oracle Service Name / SID and driver version; Snowflake Account / Warehouse / Role; MongoDB AuthSource; MySQL charset |
| Groups & tags | Custom environment groups (dev / staging / production) and color labels, plus recently used presets |
| Connection template library | Built-in industry templates for Dameng primary/standby, openGauss primary/standby, KingbaseES HA, MySQL InnoDB Cluster, PostgreSQL streaming replication, Redis Sentinel, Oracle RAC; save the current connection as a local template; import/export templates as JSON for team sharing |
| Import / export connections | Import Navicat (`.ncx`), DBeaver (JSON / XML), DataGrip (`dataSources.xml`), and RoveSQL (`.json`) configurations; export connections to JSON; redacted export without passwords, private keys, or tokens |
| Credential security | Connection configs are stored locally; passwords and tokens are never returned in plaintext to the renderer |
| SQLite convenience | Select a `.db` file or `:memory:`; missing files are created automatically |
| Built-in demo database | `RoveSQL Demo` with sample employees, departments, projects, and sales tables and data for zero-config exploration |

---

## 3. Object browsing & database management

- **Lazy-loaded object tree**: expand connection → database → schema → tables / views / collections / indexes / triggers / functions / columns on demand; search loaded objects, refresh, reconnect, disconnect; hover over a table to view comments.
- **Context actions**: create SQL query, open table data, open table designer, export data, edit/delete connection directly from tree nodes.
- **Database-level operations**: create database (with charset selection; for SQLite, create a new `.db` file), drop database, view database properties (name, engine, size, table count, charset, etc.).
- **Object management**: browse views, stored procedures, functions, sequences, triggers, events, users, tablespaces, roles, synonyms, and materialized views; view or edit DDL/definitions and save; available categories adapt to engine capabilities.
- **MongoDB collection index management**: inspect indexes, create/delete indexes with field order, unique, sparse, TTL expiration, and custom names.
- **Sessions & workspaces**: automatically save tabs, active connection, and selected database; prompt to restore the last session on startup and auto-save SQL drafts; save tab sets as named workspaces for one-click switching.

---

## 4. SQL editor

- **Editing experience**: Monaco editor with syntax highlighting, keyword coloring, line numbers, undo/redo, comment/uncomment, SQL formatting (`Ctrl+Shift+F`), and save query (`Ctrl+S`).
- **Intelligent autocomplete**: table and column metadata (cached 60 seconds in the main process per connection and active database) powers table, column, data type, and primary key suggestions, including aliases and schema qualification.
- **Flexible execution**: `Ctrl+Enter` executes the statement at the cursor or selection; `Ctrl+Shift+Enter` executes all; results and execution messages are shown in separate panes with row count and elapsed time.
- **Single-table result write-back**: conservatively detects single-table `SELECT` statements containing all primary keys and allows double-click cell edits to be written back to the database.
- **History & snippets**: execution history with search and "favorite as snippet"; snippet library with nested folders (`/`-separated paths), folder creation/filtering, snippet moving, keyword search, and import/export as `rovesql-snippets.json`.
- **Explicit transactions**: auto-commit / manual commit toggle with begin / commit / rollback (disabled automatically for drivers without support).
- **Visual explain plans**: graphical query plans for `SELECT` / `WITH` statements showing node hierarchy, index usage, estimated rows, and cost; node filtering, zoom in/out/reset, raw output, and copy plan text. Structured parsing for MySQL / PostgreSQL / SQLite; dedicated parsers for Dameng (DBMS_XPLAN tables), KingbaseES (JSON / text), openGauss / GaussDB (text plans); generic text plans for Oracle / SQL Server / ClickHouse / Snowflake.
- **Local SQL files**: save queries as local `.sql` files; periodic external-change detection prompts to reload or keep the current draft.
- **Result statistics & grouping**: one-click count / sum / avg / min / max for numeric columns; group by one or more columns, choose aggregate functions, and copy grouped results as CSV; estimated export size is shown before export with a prominent warning above 100 MB.
- **Run SQL files**: batch-execute `.sql` scripts with an optional "stop on error" mode and a summary of total, succeeded, and failed statements with per-statement timing.
- **Safety & resilience**: dangerous SQL warnings (DROP, TRUNCATE, DELETE/UPDATE without WHERE, etc.) requiring confirmation and recorded in an audit log; readable error dictionary with multilingual, multi-engine error codes and actionable troubleshooting steps including retry; one-click UTF-8 guidance for garbled Chinese text.
- **Shortcut schemes**: switch between RoveSQL / Navicat / DBeaver keymaps, or customize individual bindings with conflict detection, reset to defaults, and JSON import/export ( menus and editor stay in sync).

---

## 5. Table data browsing & editing

Everyday CRUD without writing SQL:

- **Paging & sorting**: server-side pagination, multi-column sorting, configurable page size, total row count and elapsed time; virtualized grid stays smooth on large datasets.
- **Filtering & search**: multi-condition column filters (`=`, `≠`, contains, `>`, `<`, `≥`, `≤`, is null, is not null), quick filter by cell value, full-table keyword search, saved filter presets, column settings, and frozen first column.
- **Table layout presets**: save hidden columns, frozen first column, and filter conditions as named per-table layouts (up to 20 presets).
- **Cell editing**: double-click to edit and write back, pending-change markers, apply/discard, undo (`Ctrl+Z`); batch-fill a column across selected rows.
- **Result analysis & grouping**: numeric column statistics bar (count / sum / avg / min / max) and grouped aggregation panel for the current result set.
- **Blob preview & export**: right-click binary or Hex-like fields to preview; detects PNG / JPEG / GIF / WebP images and shows both image and Hex dump views; export individual blobs as binary files.
- **Insert & delete**: form-based row insertion, paste multi-row data from Excel / CSV (matched by column name or order), and checkbox batch deletion with confirmation.
- **Copy formats**: copy cells or selected rows as CSV, TSV, JSON, INSERT statements, or WHERE clauses.
- **Jump to column**: `Ctrl+L` quickly jumps to a specified column.

---

## 6. Visual table designer (with live DDL preview)

- **Create / alter table**: visually configure table name, target database/schema, column names, data types, nullable, primary key, auto-increment, default values, table comments, and column comments.
- **Index management**: add, rename, reorder fields, and delete indexes; distinguishes unique indexes from read-only primary key / system-maintained indexes that are preserved automatically.
- **Live DDL preview**: CREATE/ALTER DDL generated in real time on the right; copy or save and execute in one click.
- **Drop table**: irreversible confirmation with a second check requiring the table name.
- **Dialect adaptation**: comments and index editing are enabled or flagged as unsupported based on the database dialect (MySQL / PostgreSQL / SQL Server / Oracle support comments and indexes; SQLite supports indexes but not comments; other engines show a restricted view).

---

## 7. Import, export & data migration

| Feature | Description |
| --- | --- |
| Data export | CSV / JSON / SQL / Markdown / XLSX; CSV includes UTF-8 BOM so Excel opens Chinese text correctly; size estimated before export with a warning above 100 MB; large tables use keyset pagination + incremental streaming without blocking the UI |
| SQL dump | "Schema only" or "Schema + data" for a single table or an entire database |
| Data import | CSV / JSON array import matched by column name; preview of the first 50 rows, column mapping, missing-column hints, and type inference; optional "ignore error rows and continue" |
| Data transfer | Migrate tables between connections (even across database types), auto-create target tables, map column types to the target dialect (including domestic database large object and bit types), filter rows, save transfer plans, and verify target row counts; preflight checks block incompatible types, length/precision overflow, NOT NULL violations, and index conflicts; plans can be exported/imported as JSON for team reuse |
| Background tasks & cancellation | Export, import, dump, transfer, and Run SQL File are unified in a task center with stage progress, cancel, retry, log viewing, and "open containing folder"; temporary files are cleaned up on cancel |

---

## 8. Comparison, backup & DBA tools

| Feature | Description |
| --- | --- |
| Schema comparison & sync script | Compare tables, columns, and indexes between two connections; summarize added/extra/changed/identical tables; choose whether to include dropping extra tables, columns, and indexes; generate sync scripts in the target dialect to copy or save; configurations can be exported/imported as JSON |
| Data comparison & sync script | Compare two tables by primary key or chosen match columns (read-only sample, up to 2,000 rows by default); summarize added/extra/changed/identical rows; optionally generate DELETE statements; output INSERT / UPDATE / DELETE sync scripts; configurations are JSON-importable/exportable |
| Scheduled backups | Configure SQL (schema only or schema + data), CSV, or JSON backup plans per connection and database/table with a minimum interval of 5 minutes; runs automatically while the app is open; atomic writes, automatic rotation (1–50 copies), run now, and execution history; desktop notifications on failure and warnings for abnormal size (< 64 B or > 500 MB) |
| Backup file browser | Built-in file list in each backup plan with refresh, open with default application, and "show in folder" |
| User & privilege management | List users, create/delete users, and grant database-level privileges (MySQL / PostgreSQL / SQL Server / Oracle / ClickHouse) with SQL preview before execution |
| SQL audit & dangerous operation reports | Record intercepted dangerous SQL and user decisions (confirmed / cancelled), distinguishing high-risk from confirmation-level events; export text audit reports or Excel reports including the dangerous SQL ledger and backup execution records; clear records |
| DBA tools (read-only first) | Access from the connection context menu: inspect active sessions and running SQL, filter by user/status/keyword, batch-terminate sessions (with per-session validation, forced double confirmation, and audit logging); browse global/session parameters with search and whitelisted online edits with confirmation; preview slow query and error logs with keyword filtering for MySQL / PostgreSQL server files, ClickHouse system log tables, SQL Server error logs, Oracle alert views, and Redis slowlog; Redis connections additionally provide memory metrics and slow-query diagnosis; unsupported engines show clear messages |
| Diagnostics & logs | Auto-collect app version, system environment, memory and active connection counts, redacted connection list, and recent task logs (no passwords/secrets), copyable or exportable; application logs are written by level (debug / info / warn / error) with size-based rotation (2 MB per file, 5 files retained) and automatic credential redaction; filter, export, or clear via Help → View Application Logs |

---

## 9. Auxiliary tools & experience

- **Command palette (`Ctrl+K`)**: search and run commands such as new connection, new query, new table, import connections, run SQL file, database search, ER diagram, switch theme/sidebar, and feedback.
- **Quick open (`Ctrl+P`)**: type a table name to jump to it; `Ctrl+Tab` / `Alt+1..9` switch tabs.
- **Find in database**: global search by object name, table data keyword, or both, with regex, case sensitivity, search history, and scope (object names / table data / all).
- **ER model visualization**: generate diagrams from foreign-key relationships; drag table boxes with auto-saved positions, zoom, auto-layout, table aliases, and visible column configuration; switch to Mermaid source, copy, or save `.mmd`; export SVG images and PDF documents, plus Markdown / HTML schema design documents.
- **Background task center**: view stage progress, logs, cancel/retry for long-running tasks; warnings for abnormal export/backup sizes; status bar shows live memory usage and active connection count.
- **Themes & layout**: light / dark / follow system; resizable sidebar and editor/results split with persisted sizes and double-click reset.
- **Multi-workspace sessions**: save and switch named workspaces; restore the last session and SQL drafts automatically.
- **Disconnect resilience & auto-reconnect**: distinguishes network/SSH transients from authentication errors; read-only idempotent queries transparently rebuild the connection and retry once (write statements are never retried); after a disconnect, the renderer retries with capped exponential backoff (up to 3 attempts), showing progress, immediate retry, and stop controls, with application logging.
- **Feature voting**: vote for the capabilities you want most; votes are stored locally and can be exported as feedback.
- **Auto-update**: Help → Check Updates downloads and installs new versions in one click while preserving settings and connections.
- **Feedback**: in-app "Feedback & Suggestions" entry supporting attached diagnostics and task logs, plus WeChat contact with the author.

---

## 10. Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + K` | Open command palette |
| `Ctrl + P` | Quick open object (jump to table) |
| `Ctrl + L` | Jump to column |
| `Ctrl + Enter` | Execute SQL (statement at cursor / selection) |
| `Ctrl + Shift + Enter` | Execute all statements |
| `Ctrl + Shift + F` | Format SQL |
| `Ctrl + /` | Comment / uncomment |
| `Ctrl + S` | Save query |
| `Ctrl + Tab` / `Alt + 1..9` | Switch tabs |
| `Ctrl + B` | Show / hide sidebar |
| `Ctrl + N` | New connection |
| `Ctrl + T` | New SQL query |
| `Ctrl + F` | Find in database |
| `Ctrl + Shift + R` | Run SQL file |
| `Ctrl + W` | Close current tab |

> These are the default RoveSQL keybindings (`Cmd` on macOS). Switch to the Navicat or DBeaver scheme in settings, or customize individual bindings with JSON import/export.

---

## 11. Driver capability matrix

Capabilities are declared by each database driver; the UI automatically enables or disables features accordingly.

| Database | SQL query | DDL / table design | Explicit transactions | Cell editing | Data export | Database management | SQL scripts | SQL dump | Find in DB | ER model |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| SQLite | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| MySQL / MariaDB | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| PostgreSQL | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| SQL Server | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Oracle | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| ClickHouse | ✓ | ✓ | — | — | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Snowflake | ✓ | ✓ | — | ✓ | ✓ | — | — | — | — | — |
| MongoDB | — | — | — | ✓ | ✓ | — | — | — | — | — |
| Redis | — | — | — | ✓ | ✓ | — | — | — | — | — |

> Notes: MongoDB and Redis are document/cache engines focused on object-tree browsing and key-value/document editing; they do not support SQL or DDL. ClickHouse does not support transactions or cell editing. Snowflake supports query, DDL, cell editing, and export only.
>
> Specialized feature scope: visual explain plans support MySQL / PostgreSQL / SQLite (structured parsing), Dameng / KingbaseES / openGauss / GaussDB (domestic database parsers), and Oracle / SQL Server / ClickHouse / Snowflake (generic text plans); session management and parameter browsing support MySQL / PostgreSQL / KingbaseES / openGauss / Dameng / Oracle / SQL Server / ClickHouse; log preview supports MySQL and PostgreSQL-family engines; user & privilege management supports MySQL / PostgreSQL / SQL Server / Oracle / ClickHouse; table/column comments and index editing support MySQL / PostgreSQL / SQL Server / Oracle (SQLite supports indexes only); collection index management supports MongoDB; catalog items such as tablespaces, roles, synonyms, and materialized views appear when available per engine (MySQL / PostgreSQL / Oracle / SQL Server / ClickHouse); backup formats depend on driver support for SQL dumps and data export.

---

## 12. Architecture highlights

- **Main / renderer separation**: the Electron main process owns connections, drivers, and file I/O, communicating with the React renderer over IPC channels.
- **Lazy driver loading**: database drivers are dynamically imported on demand; native modules load only when a connection of that type is actually established.
- **SQLite worker thread**: the SQLite driver runs in a dedicated Worker thread so the UI remains responsive during queries and streaming exports.
- **Unified task hooks**: long-running operations report progress via `TaskHooks` and support cooperative cancellation; file writes use `.part` temporary files plus atomic rename.
- **Shared configuration layer**: shortcut schemes, keybinding overrides, i18n messages, DDL dialects, diff algorithms, and reconnect policies live in `src/shared` and are shared by main and renderer.
- **Two-layer reconnect strategy**: the main process transparently retries read-only idempotent queries once on transient disconnects, while the renderer performs capped exponential backoff via `connection:status` events and presents an interruptible recovery notice.
- **Extensibility**: adding a database engine requires implementing the `DbDriver` interface, adding a `DbType` enum member, and registering a factory and metadata in the driver registry — no changes to UI or IPC layers.

---

## 13. Roadmap (not yet delivered)

> Based on *RoveSQL Follow-up Optimization Directions*. This section lists only planned items not yet shipped; delivered capabilities appear in the chapters above.

### 13.1 Database engine depth

- **Domestic database details**: stored procedure debugging, package management, sequence cache parameters, tablespace and role management for Dameng, KingbaseES, and openGauss; compatibility with legacy enterprise deployments such as MySQL 5.6, Oracle 10g, and older TiDB versions.
- **Object management**: full editing support for the MySQL event scheduler.
- **NoSQL enhancements**: full Redis cluster and sentinel operations (slowlog and memory diagnostics are already delivered); visual MongoDB aggregation editor, index analysis, and `explain` interpretation.
- **Migration & diff algorithms**: sharded data comparison to avoid loading very large tables at once.

### 13.2 DBA tools enhancement

> Session filtering by user/status, batch termination, and multi-engine log preview are already delivered (see Chapter 8); future work includes direct server log reading for domestic databases and session metric charts.

### 13.3 Engineering & stability

- **Electron memory management**: memory release and leak investigation after multiple tabs, large queries, and repeated exports.
- **Resumable long tasks**: resume large exports/transfers from the last processed position after a disconnect instead of restarting.
- **macOS permission adaptation**: file access, SSH private key reading, and enterprise endpoint security compatibility.

### 13.4 Explicitly out of scope

**AI assistant & MCP**, **server / web edition** (staying a desktop client to preserve local connections and SSH tunnels), **many niche languages**, and **complex BI charts**. The Linux build has not yet been delivered.
