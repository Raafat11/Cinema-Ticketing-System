# Cinema Ticketing System – Oracle Database 2 Project
## Schema
- `MOVIES` (MovieID, Title, Genre, TicketPrice, ShowCapacity)
- `CUSTOMERS` (CustomerID, Name, Phone)
- `TICKETS` (TicketID, MovieID, CustomerID, ShowDate, Price, Status) – transaction table
- `TICKETS_LOG` (LogID, TicketID, ActionType, ActionTime) – filled by the trigger

Ticket status: `VALID`, `USED`, `CANCELLED`. A cancelled ticket does not occupy a seat.

## Files
| File | Run as | Content |
|---|---|---|
| `SYSTEM_FREEPDB11.sql` | SYSTEM | Creates `MANAGER_ROLE` and `MANAGER_USER`, plus dictionary checks |
| `MANAGER_USER.sql` | MANAGER_USER | Creates USER1 and USER2, grants privileges, ALTER USER demo, SID/SERIAL#, blocking monitor query |
| `USER1.sql` | USER1 | Sequences, tables, reference data, grants to USER2, 3 functions, procedure, report, 2 views, trigger, deadlock steps |
| `USER2.sql` | USER2 | Inserts 5 tickets, calls `SELL_TICKET`, views, trigger demo, blocking and deadlock steps |

## Execution order
1. `SYSTEM_FREEPDB11.sql` – create the manager role and user.
2. `MANAGER_USER.sql` – create USER1 and USER2 and grant privileges (ALTER USER demo included).
3. `USER1.sql` – create all objects and load reference data.
4. `USER2.sql` – insert tickets and call the procedure.
5. Re-run the function tests and the report from `USER1.sql` after USER2 has inserted data.
6. Blocking and deadlock demos use three open sessions (see below).

Users: `MANAGER_USER / Manager123`, `USER1 / User1_123`, `USER2 / User2_123`.

## Parts (a)–(k)
- **a)** Manager role with system privileges; USER1 gets `CREATE SESSION WITH ADMIN OPTION` and uses it to grant `CREATE SESSION` to USER2; object privileges to USER2 (`SELECT ... WITH GRANT OPTION` on MOVIES); verified in `DBA_*` and `USER_TAB_PRIVS_*` views.
- **b)** Tables with PK, FK, CHECK, UNIQUE and NOT NULL; 4 sequences; 6 movies and 6 customers.
- **c)** `ALTER USER USER2` (lock, unlock, quota) by the Manager, then username, SID and SERIAL# from `V$SESSION`.
- **d)** `FN_AVG_PRICE_BY_GENRE`, `FN_TOTAL_SPENT`, `FN_MOST_WATCHED_MOVIE`.
- **e)** `SELL_TICKET(movie, customer, show_date)`: -20001 show sold out (plus -20002 to -20007 for input validation).
- **f)** Cursor FOR LOOP report with IF/ELSIF (Upcoming / Watched / Cancelled).
- **g)** Seats sold, seats remaining and revenue per show.
- **h)** `V_TICKETS_DETAILS`, `V_TICKETS_SUMMARY`.
- **i)** Blocking: USER1 updates ticket 1001 without commit → USER2 updates the same row and waits → Manager queries `V$SESSION` (`ROLE_IN_LOCK` shows BLOCKER / WAITING SESSION) → USER1 commits → USER2 completes.
- **j)** Deadlock between `TICKETS` (ticket 1001) and `MOVIES` (movie 1): USER1 updates ticket → USER2 updates movie → USER1 updates movie (waits) → USER2 updates ticket → `ORA-00060` → ROLLBACK in both sessions.
- **k)** `TRG_TICKETS_LOG` (AFTER INSERT OR UPDATE, row level) writes to `TICKETS_LOG`.

## Notes
- Run `SET SERVEROUTPUT ON` before the report block.
- Dates in the sample data are relative to `SYSDATE`, so run all scripts on the same day.
