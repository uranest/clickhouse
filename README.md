<p align="center">
  <img src="https://raw.githubusercontent.com/uranest/core/main/assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">clickhouse</h1>

<p align="center">
  ClickHouse over HTTP for <a href="https://github.com/uranest/ura">ura</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
  <img src="https://img.shields.io/badge/deps-core%20http%20json-555" alt="deps core http json">
</p>

---

ClickHouse HTTP driver for Ura. The server listens on port `8123` by default. Queries come back as rows of text, the same shape as the Postgres driver.

## Use

```ura
use "@/core"
use "@/clickhouse"

fn main() i32:
    login Clickhouse::Login = {
        host: "127.0.0.1",
        port: 8123,
        user: "default",
        password: "",
        name: "default"
    }
    db Clickhouse = match Clickhouse::open(login):
                    case fail(e):
                        io::err(e.chars())
                        return 1
                    case ok(got):
                        got

    match db.query("SELECT 1 AS n"):
        case fail(e):
            io::err(e.chars())
            return 1
        case ok(rows):
            for row in rows:
                io::out($"{row[0]}\n")

    match db.close():
        case fail(e):
            io::err(e.chars())
            return 1
    return 0
```

## API

| Call | Result |
|---|---|
| `Clickhouse::open(login)` | `Promise<Clickhouse>`; `Clickhouse::Login` fields `host`, `port`, `user`, `password`, `name`, `timeout` |
| `db.exec(sql)` | `Status` |
| `db.query(sql)` | `Promise<Rows>` |
| `db.close()` | `Status` |

`port` `0` means `8123`. An empty `name` means `default`.

## Tests

```
ura tests && ./check
```

The tests read `CLICKHOUSE_HOST`, `CLICKHOUSE_PORT`, `CLICKHOUSE_USER`, `CLICKHOUSE_PASSWORD`, and `CLICKHOUSE_DB`. With no `CLICKHOUSE_USER`, they skip.

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

No demo app in this tree uses it yet.

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
