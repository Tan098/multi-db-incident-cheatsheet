# Multi-Database Incident Triage Cheatsheet & Production SQL Pitfalls (9 Engines)

A fast, copy-ready cross-database reference for **DBAs, backend engineers, SREs, and L2/L3 support teams** switching between database engines during a production incident (**Oracle, SQL Server, PostgreSQL, MySQL, MariaDB, IBM Db2, SQLite, MongoDB, and Redis**).

> **Need the full 162-script offline bundle + 1-file Offline Web UI & Local Log Redactor?**
> Jump to **[Full Offline Toolkit (v1.0.0)](#-full-offline-toolkit-162-scripts--1-file-html-ui--local-log-redactor)** or grab it directly on Gumroad: **[tanvcm.gumroad.com/l/multi-db-toolkit](https://tanvcm.gumroad.com/l/multi-db-toolkit)**

---

## 1. 1-Line Incident Diagnostics Matrix (9 Engines)

| Incident Task | Oracle | SQL Server | PostgreSQL | MySQL 8.x | MariaDB | IBM Db2 LUW | SQLite | MongoDB (`mongosh`) | Redis |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Active sessions** | `SELECT sid,serial#,sql_id,event FROM gv$session WHERE status='ACTIVE' AND type='USER'` | `SELECT session_id,status,wait_type,cpu_time FROM sys.dm_exec_requests WHERE session_id>50` | `SELECT pid,usename,state,wait_event_type,wait_event,LEFT(query,120) FROM pg_stat_activity WHERE state<>'idle'` | `SHOW FULL PROCESSLIST;` | `SHOW FULL PROCESSLIST;` | `SELECT application_handle,session_auth_id,client_wrkstnname FROM TABLE(MON_GET_CONNECTION(NULL,-2))` | Single-writer lock (`PRAGMA busy_timeout;`) | `db.currentOp({active:true, secs_running:{$gte:1}})` | `CLIENT LIST` |
| **Blocking / Locks** | `SELECT sid,serial#,blocking_session,event,seconds_in_wait FROM gv$session WHERE blocking_session IS NOT NULL` | `SELECT session_id,blocking_session_id,wait_type,wait_time FROM sys.dm_exec_requests WHERE blocking_session_id>0` | `SELECT pid,pg_blocking_pids(pid),wait_event,LEFT(query,120) FROM pg_stat_activity WHERE cardinality(pg_blocking_pids(pid))>0` | `SELECT requesting_engine_transaction_id,blocking_engine_transaction_id FROM performance_schema.data_lock_waits;` | `SELECT r.trx_mysql_thread_id waiter,b.trx_mysql_thread_id blocker FROM information_schema.INNODB_LOCK_WAITS w JOIN information_schema.INNODB_TRX r ON r.trx_id=w.requesting_trx_id JOIN information_schema.INNODB_TRX b ON b.trx_id=w.blocking_trx_id;` | `SELECT req_application_handle,hld_application_handle,lock_mode_requested FROM TABLE(MON_GET_APPL_LOCKWAIT(NULL,-2))` | `PRAGMA journal_mode;` (`WAL` reduces reader/writer blocking) | `db.currentOp({waitingForLock:true})` | `CLIENT LIST` (check `flags=b`) |
| **Top slow queries** | `SELECT sql_id,executions,ROUND(elapsed_time/1e6,2) sec FROM gv$sql ORDER BY elapsed_time DESC FETCH FIRST 10 ROWS ONLY` | `SELECT TOP 10 total_elapsed_time/execution_count AS avg_us,execution_count FROM sys.dm_exec_query_stats ORDER BY 1 DESC` | `SELECT queryid,calls,ROUND(mean_exec_time::numeric,2) avg_ms,LEFT(query,120) FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10` | `SELECT LEFT(digest_text,120),count_star,ROUND(avg_timer_wait/1e9,2) avg_ms FROM performance_schema.events_statements_summary_by_digest ORDER BY sum_timer_wait DESC LIMIT 10` | `SELECT LEFT(digest_text,120),count_star,ROUND(avg_timer_wait/1e9,2) avg_ms FROM performance_schema.events_statements_summary_by_digest ORDER BY sum_timer_wait DESC LIMIT 10` *(requires `performance_schema=ON`; off by default)* | `SELECT num_executions,total_act_time,VARCHAR(SUBSTR(stmt_text,1,120),120) FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-2)) ORDER BY total_act_time DESC FETCH FIRST 10 ROWS ONLY` | `EXPLAIN QUERY PLAN <sql>;` | `db.system.profile.find().sort({millis:-1}).limit(10)` | `SLOWLOG GET 20` |
| **Error / Alert log** | `SELECT originating_timestamp,SUBSTR(message_text,1,200) FROM v$diag_alert_ext WHERE originating_timestamp>SYSTIMESTAMP-1` | `EXEC xp_readerrorlog 0, 1, N'Error';` *(VM/On-Prem)* | `SELECT name,setting FROM pg_settings WHERE name IN ('log_directory','log_filename');` | `SELECT logged,prio,error_code,data FROM performance_schema.error_log ORDER BY logged DESC LIMIT 50;` | `SHOW VARIABLES LIKE 'log_error';` | `SELECT timestamp,msgseverity,SUBSTR(msg,1,200) FROM SYSIBMADM.PDLOGMSGS_LAST24HOURS WHERE msgseverity IN ('C','E','S')` | `PRAGMA quick_check;` / `PRAGMA foreign_key_check;` | `db.adminCommand({getLog:'global'})` | `INFO errorstats` / `LATENCY DOCTOR` |
| **Disk / Space usage** | `DBA_TABLESPACES` + `DBA_DATA_FILES` + `DBA_FREE_SPACE` | `sys.database_files` + `sys.dm_db_log_space_usage` | `pg_total_relation_size(relid)` + `n_dead_tup` in `pg_stat_user_tables` | `information_schema.TABLES` (`data_length + index_length`) | `information_schema.TABLES` + `Innodb_buffer_pool_*` | `SELECT tbsp_name,tbsp_used_pages,tbsp_usable_pages FROM TABLE(MON_GET_TABLESPACE('',-2))` | `PRAGMA page_count; PRAGMA freelist_count;` | `db.getCollection(c).stats()` | `INFO memory` / `MEMORY DOCTOR` |
| **Cancel query (soft)** | `ALTER SYSTEM CANCEL SQL 'sid,serial#,@inst_id';` *(18c+)* | *(No query-only cancel; use `KILL`)* | `SELECT pg_cancel_backend(<pid>);` | `KILL QUERY <thread_id>;` | `KILL QUERY <thread_id>;` | `CALL SYSPROC.WLM_CANCEL_ACTIVITY(...)` | `sqlite3_interrupt()` | `db.killOp(<opid>)` | `SCRIPT KILL` *(read-only Lua)* |
| **Kill session (hard)** | `ALTER SYSTEM KILL SESSION 'sid,serial#,@inst_id' IMMEDIATE;` | `KILL <session_id>;` | `SELECT pg_terminate_backend(<pid>);` | `KILL <thread_id>;` | `KILL <thread_id>;` | `FORCE APPLICATION (<app_handle>);` | Stop the owning process | `db.killOp(<opid>)` | `CLIENT KILL ID <id>` |

---

## 2. Modern vs Legacy Breaking Changes (Why Queries Fail on Older Servers)

| Engine | Modern LTS | Older / Legacy Servers | Breaking Catalog or Syntax Change |
| :--- | :--- | :--- | :--- |
| **PostgreSQL** | 13 – 17 | 9.6 – 12 | `pg_stat_statements` renamed `total_time` / `mean_time` → `total_exec_time` / `mean_exec_time` in PG 13. PG 9.6 `pg_stat_replication` uses `sent_location` instead of `sent_lsn`. |
| **MySQL** | 8.0 / 8.4 | 5.6 / 5.7 | `information_schema.INNODB_LOCKS` & `INNODB_LOCK_WAITS` were **removed** in MySQL 8.0 and replaced by `performance_schema.data_locks` & `data_lock_waits`. `performance_schema.error_log` requires 8.0.22+. |
| **Oracle** | 18c / 19c / 23ai | 10g / 11g / 12c | `FETCH FIRST n ROWS ONLY` & `GENERATED AS IDENTITY` require 12c+ (10g/11g need `ROWNUM` + `SEQUENCE`). `DBMS_SESSION.SLEEP` & `ALTER SYSTEM CANCEL SQL` require **18c+** (11g/12c need `DBMS_LOCK.SLEEP`). |
| **SQL Server** | 2016 SP1 – 2022 | 2008 R2 – 2014 | `CREATE OR ALTER`, Query Store (`sys.query_store_*`), `FOR JSON`, and `sys.dm_db_log_space_usage` do not exist on 2008 R2 (use `DBCC SQLPERF(LOGSPACE)`, `FOR XML`, `RAISERROR`). |
| **IBM Db2** | LUW 11.1 – 12.1 | LUW 9.7 – 10.5 | Modern `TABLE(MON_GET_*)` functions vs legacy `SYSIBMADM.MON_LOCKWAITS`, `TOP_DYNAMIC_SQL`, `TBSP_UTILIZATION`. Note: `UOW_LOG_SPACE_USED` lives on `MON_GET_UNIT_OF_WORK`, not `MON_GET_CONNECTION`. |
| **MongoDB** | 6.0 – 8.0 (`mongosh`) | 4.0 – 5.0 (`mongo`) | Legacy `mongo` shell lacks modern Node/ES helpers; `$currentOp` & `$collStats` aggregation stages vs legacy `db.currentOp()` & `coll.stats()` helpers. |
| **Redis** | 6.2+ / 7.x | 4.x / 5.x | `INFO errorstats` & `INFO latencystats` require Redis 6.2+; `CLIENT LIST TYPE` requires Redis 5.0+ (unavailable on Redis 4.x). |

---

## 3. Six Production SQL Pitfalls

While reviewing and testing cross-database diagnostic & production templates across 9 database engines (combining DBA code review with live Docker CI on failure/rollback paths and least-privilege monitoring roles), we ran into six classic traps in snippets commonly copy-pasted online:

### 1) Oracle: Fetching Across `COMMIT` Causes `ORA-01555` (Instead of Preventing It)
Many "safe chunked update" examples open a single cursor (`OPEN c_targets`), then loop over `FETCH c_targets BULK COLLECT ... LIMIT 1000`, run `FORALL ... UPDATE`, and `COMMIT` inside the loop.
- **Why it fails:** `OPEN c_targets` pins the read-consistency SCN to the start of the loop. Every `COMMIT` releases your own undo blocks for reuse; on an active table, subsequent `FETCH` calls fail with **`ORA-01555: snapshot too old`**.
- **Fix:** Never hold a cursor open across `COMMIT`. Query each batch with a fresh `SELECT ROWID BULK COLLECT INTO l_rowids ... WHERE status = p_old_status AND ROWNUM <= l_limit;` inside the loop so every chunk gets a fresh read SCN, and use `$IF DBMS_DB_VERSION.VERSION >= 18 $THEN DBMS_SESSION.SLEEP(...) $ELSE DBMS_LOCK.SLEEP(...) $END` if you support both 12c and 18c+.

### 2) PostgreSQL: `COMMIT` Inside `BEGIN ... EXCEPTION` Always Fails (`SQLSTATE 2D000`)
In PL/pgSQL `PROCEDURE`s, putting `ROLLBACK` or `COMMIT` inside an `EXCEPTION WHEN OTHERS` handler (or inside the `BEGIN` block that has an `EXCEPTION` clause) throws:
```text
ERROR: cannot commit while a subtransaction is active (SQLSTATE 2D000)
```
- **Fix:** A `BEGIN ... EXCEPTION ... END;` block creates an internal subtransaction. Capture `GET STACKED DIAGNOSTICS` and set `v_failed := TRUE;` inside the inner block, let the inner block close, and only execute `ROLLBACK; PERFORM fn_log_error(...); COMMIT;` in the outer procedure body.

### 3) MySQL / MariaDB: Error Log Rows Quietly Roll Back When `autocommit = 0`
In a stored procedure `EXIT HANDLER FOR SQLEXCEPTION`, calling `ROLLBACK; CALL sp_log_error(...); RESIGNAL;` works in interactive shells (`autocommit=1`), **but loses the error log row in production apps** using JDBC/SQLAlchemy/ORM pools where `autocommit=0`:
- After `ROLLBACK`, `INSERT INTO app_error_log` starts a new uncommitted transaction. When the client catches `RESIGNAL` and issues a safety `conn.rollback()`, your error log row is wiped out.
- **Fix:** Add an explicit `COMMIT;` right after `CALL sp_log_error(...)` and before `RESIGNAL;`. Also log `USER()` rather than `CURRENT_USER()` — inside `SQL SECURITY DEFINER` procedures, `CURRENT_USER()` records the procedure owner instead of the connected app user.

### 4) SQL Server: `Msg 1934` When Running XML Diagnostics via `sqlcmd`
DMV/Extended Events queries that shred `.value(...)` or `.nodes(...)` on XML columns fail under legacy `sqlcmd` flags with `SELECT failed because the following SET options have incorrect settings: 'QUOTED_IDENTIFIER'`. Always prepend `SET QUOTED_IDENTIFIER ON;` to SQL Server diagnostic scripts that touch XML plans or ring buffers.

### 5) Least-Privilege Monitoring Surprises (`pg_monitor` & `SELECT_CATALOG_ROLE`)
- **PostgreSQL:** Wrapping `pg_current_logfile()` inside `CASE WHEN has_function_privilege(...) THEN pg_current_logfile() END` **still fails with `permission denied`** for non-superusers (`pg_monitor`), because PostgreSQL checks function `EXECUTE` privilege during query startup before evaluating `CASE`. Read `pg_settings` (`log_directory`, `log_filename`) instead.
- **Oracle:** `GRANT SELECT_CATALOG_ROLE TO monitor_ro;` covers `V$SESSION` and `GV$SQL`, **but does not grant access to `V$DIAG_ALERT_EXT`** (`ORA-00942`). Grant `SELECT ON SYS.V_$DIAG_ALERT_EXT` explicitly for read-only alert log queries.

### 6) Sanitizing SQL & Logs Before Pasting into LLMs or Support Tickets
Diagnostic queries (`pg_stat_activity`, `v$sql`, `sys.dm_exec_sql_text`) often return live SQL containing customer account numbers, emails, or string literals (`WHERE account_no = '9704...'` or `STK 1903-6677-8899`).
- Mask single-quoted SQL literals, connection URIs, ADO.NET strings, `DB_PASSWORD=`/`PGPASSWORD=`, CLI flags (`mysql -p...`, `redis-cli -a ...`), and hyphenated bank accounts **before** sharing logs externally.
- Remember that pattern-based regex redaction reduces exposure risk but cannot catch 100% of unstructured secrets (such as unquoted passwords containing spaces or lowercase free-text names) — always visually review diffs or share **zero-raw-line error-code summaries** under strict NDAs.

---

## 📦 Full Offline Toolkit (162 Scripts + 1-File HTML UI + Local Log Redactor)

If you work in restricted, air-gapped, or multi-client environments and want the complete, CI-tested offline package ready to drop onto a laptop or bastion host:

👉 **[Get Multi-DB Production Toolkit (v1.0.0) on Gumroad](https://tanvcm.gumroad.com/l/multi-db-toolkit)**

![Common Runner — 9 Databases, Modern & Legacy Tiers, Read-Only Diagnostics](assets/preview_runner.jpg)

![Offline Log & SQL Output Redactor — Highlighted Diff & AI-Safe Summary](assets/preview_redactor.jpg)

### What's in the Full Package:
- **162 Production Scripts (`modern/` + `legacy/` tiers across all 9 DBs):** Read-only diagnostics (`locks`, `slow`, `active`, `disk`, `errors`, `ddl`), dry-run session cancel/kill generators, and production templates (error loggers, chunked batch updates, audit triggers, keyset pagination, deadlock retry & Redis Lua atomic locks).
- **1-File Offline Web UI (`toolkit_offline_ui.html`):** Runs from `file://` with strict `Content-Security-Policy: default-src 'none'` (zero network requests, zero server setup).
- **3 Zero-Dependency CLIs & 3-Way Local Log Redactor:** `toolkit.ps1` (Windows PowerShell 5.1+), `toolkit.sh` (Bash 3.2+), and `toolkit.py` (Python 3.8+ stdlib, supports `.gz` streaming), verified across 46 cross-engine parity & secret-redaction checks plus live Docker CI (PostgreSQL 9.6/12/16, MySQL 5.6/5.7/8.4, MariaDB 10.1/10.5/11.4, SQL Server 2017/2019/2022, Oracle XE 11g/18c/23ai, IBM Db2 12.1, MongoDB 4.4/7, Redis 4/5/7, SQLite 3.x).

---

## License (This Repository)

The cheatsheet tables and notes in this public repository are licensed under the [MIT License](LICENSE).
