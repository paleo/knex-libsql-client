# knex-libsql-client

A [Knex](https://knexjs.org/) dialect for [@libsql/client](https://github.com/tursodatabase/libsql-client-ts).

## Install

```bash
npm install knex @libsql/client knex-libsql-client
```

## Usage

Local database:

```ts
import { createLibsqlKnex } from "knex-libsql-client";

const db = createLibsqlKnex({
  connection: {
    url: "file:./my.db",
    initCommands: ["PRAGMA foreign_keys = ON"],
  },
});

const rows = await db("users").select("*");
```

In-memory database:

```ts
const db = createLibsqlKnex({
  connection: {
    url: ":memory:",
    initCommands: ["PRAGMA foreign_keys = ON"],
  },
});
```

Remote database (Turso / LibSQL server):

```ts
const db = createLibsqlKnex({
  connection: {
    url: "libsql://your-db.turso.io",
    authToken: process.env.TURSO_AUTH_TOKEN,
    initCommands: ["PRAGMA foreign_keys = ON"],
  },
});
```

### Connection options

| Option | Description |
| --- | --- |
| `url` | Database URL. Use `file:./path/to/db.sqlite` for a local file, `:memory:` for in-memory, or an `https://` / `wss://` URL for a remote LibSQL server (e.g. Turso). |
| `filename` | Alternative to `url` for local files — converted to a `file:` URL automatically. |
| `authToken` | Auth token for remote LibSQL connections. |
| `initCommands` | Array of SQL statements to execute on each new connection, in order. Useful for PRAGMAs such as `PRAGMA foreign_keys = ON`. A failure in any command discards the connection. |

## Local environment installation

```sh
mkdir .plans
npx -y alignfirst workspace setup
```

## License

MIT
