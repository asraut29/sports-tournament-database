# Sports Tournament Database

A relational database for hockey tournaments, with a Java desktop app for querying it. I built it with two teammates for CPSC 304 (Introduction to Relational Databases).

## What it does

The database has 14 tables covering teams, players, coaches, referees, matches, tournaments, stadiums, tickets and spectators. From the app you can:

- Add, update and delete teams
- Filter teams, choose which columns to show, and find the teams in a given match
- Compare minimum and maximum stats with grouped and nested queries
- Find spectators who have watched every match

## How it's organized

| Path | Contents |
|---|---|
| `sql/schema.sql` | Creates the tables and adds sample data |
| `src/database` | Oracle connection and all SQL queries |
| `src/ui` | The Swing windows, starting with `DatabaseGUI` |
| `src/model`, `src/util` | The team model and a query-printing helper |

## Run it

You need a JDK, an Oracle database, and Oracle's JDBC driver (`ojdbc8.jar`) saved in a `lib` folder.

1. Run `sql/schema.sql` on your database. On the first run, the `DROP TABLE` lines will report errors because there's nothing to drop yet.
2. The app connects to `localhost:1522`. If yours is elsewhere, change `ORACLE_URL` in `src/database/DatabaseConnectionHandler.java`.
3. Set your login, then compile and start the app (macOS or Linux):

```bash
export ORACLE_USER=your_username
export ORACLE_PASSWORD=your_password
javac -d out -cp lib/ojdbc8.jar $(find src -name "*.java")
java -cp out:lib/ojdbc8.jar ui.DatabaseGUI
```

The sample people and ID numbers are made up.

## Tools

Java, Swing, JDBC, Oracle SQL
