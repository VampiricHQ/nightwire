# Nightwire database support

| Provider | Configuration | Build |
| --- | --- | --- |
| SQLite | Default file | Standard |
| Hemocortex embedded | File ending in `.hcx` | Standard |
| Hemocortex server | `hc://127.0.0.1:PORT` | Standard, separate journal owner |
| [PostgreSQL 18](../POSTGRES.md) | `pg:PATH` | Standard, loopback fixture |
| [MySQL 8.4](../MYSQL.md) | `mysql:PATH` | Comparison build, one worker over a private socket |
| [MongoDB 8.0](../mongodb/README.md) | `mongo:PORT` | Native comparison build, single-member replica |

The [main guide](../README.md) covers local setup. All six configurations serve the private board. MongoDB uses a separate receipt for each voter and story. A pair of simultaneous submissions should receive two redirects and produce one vote. In an early run four immediate attempts could finish before the winning transaction committed. A confirmed pre-commit write failure now waits 2, 8, 32 or 96 milliseconds before retrying in a fresh transaction. An unknown commit returns 503 and requires checking the board.

The [live test](../mongodb/http/provider_tests.blood) repeats the vote race on sixteen fresh boards. See [MongoDB setup](../mongodb/README.md) for the replica command. The MongoDB executable omits shared play, moderation and scheduled cleanup. Use disposable fictional data only.
