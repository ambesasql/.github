# AmbesaSQL®

**Standard SQL and native nested JSON.**

AmbesaSQL® is a SQL database for .NET: a server for all your applications, or the engine embedded in one of them. A query returns complete objects, with their relations already nested, without JOINs.

More at [ambesasql.com](https://ambesasql.com).

## Public repositories

| Repository | What it is |
|---|---|
| [ambesasql-abstractions](https://github.com/ambesasql/ambesasql-abstractions) | The contracts: the interfaces for storage, cryptography, random values and SQL, with the tests that check your own implementation |
| [ambesasql-protocol](https://github.com/ambesasql/ambesasql-protocol) | The wire protocol of AmbesaSQL® Server for .NET: the messages that its clients and the server exchange |
| [ambesasql-client](https://github.com/ambesasql/ambesasql-client) | The .NET client of AmbesaSQL® Server: the same interfaces as the embedded engine, with a connection pool, always over TLS |
| [ambesasql-objects](https://github.com/ambesasql/ambesasql-objects) | .NET objects from the JSON that AmbesaSQL® returns, on the client or on the embedded engine |
| [ambesasql-data](https://github.com/ambesasql/ambesasql-data) | The ADO.NET provider of AmbesaSQL®, for the server or for the embedded engine |
| [ambesasql-dapper](https://github.com/ambesasql/ambesasql-dapper) | Dapper support for AmbesaSQL®: queries that give nested objects, and the types that Dapper does not read on its own |
| [ambesasql-entityframeworkcore](https://github.com/ambesasql/ambesasql-entityframeworkcore) | The Entity Framework Core provider of AmbesaSQL®: LINQ, SaveChanges, migrations and scaffold |
| [ambesasql-odbc](https://github.com/ambesasql/ambesasql-odbc) | The ODBC driver of AmbesaSQL® Server, for Windows and Linux |
| [ambesasql-shell](https://github.com/ambesasql/ambesasql-shell) | The console `ambesasql`: SQL for AmbesaSQL® Server from the command line |
| [ambesasql-storage-disk](https://github.com/ambesasql/ambesasql-storage-disk) | The storage on disk of the embedded engine, for Windows, Linux and macOS |
| [ambesasql-storage-memory](https://github.com/ambesasql/ambesasql-storage-memory) | The storage in memory of the embedded engine, for tests and temporary databases |
| [ambesasql-storage-browser](https://github.com/ambesasql/ambesasql-storage-browser) | The storage in the browser of the embedded engine, for WebAssembly applications |
| [ambesasql-cryptography-dotnet](https://github.com/ambesasql/ambesasql-cryptography-dotnet) | The cryptography of .NET for the embedded engine, with no algorithm of our own |
| [ambesasql-cryptography-browser](https://github.com/ambesasql/ambesasql-cryptography-browser) | The cryptography of the browser, WebCrypto, for the engine in WebAssembly applications |
| [ambesasql-randomness-dotnet](https://github.com/ambesasql/ambesasql-randomness-dotnet) | The random values of .NET for the embedded engine: `RANDOM()` and the UUID functions |
| [ambesasql-docs](https://github.com/ambesasql/ambesasql-docs) | The documentation, published at [docs.ambesasql.com](https://docs.ambesasql.com): SQL reference, examples, guides and migration, in English and Spanish |
| [ambesasql-specifications](https://github.com/ambesasql/ambesasql-specifications) | The specifications of the wire protocol and of the `PASSWORD` type, for whoever implements them |
| [ambesasql-migration](https://github.com/ambesasql/ambesasql-migration) | The library that converts the SQL and the documents of other databases to AmbesaSQL®: SQL Server, PostgreSQL, MySQL, MariaDB, Oracle, SQLite, Cassandra, Cosmos DB, Couchbase, MongoDB and DynamoDB |
| [ambesasql-converter](https://github.com/ambesasql/ambesasql-converter) | The converter from the SQL of other engines to AmbesaSQL®. It runs in the browser, and the SQL is not sent anywhere |
| [ambesasql-mcp](https://github.com/ambesasql/ambesasql-mcp) | The MCP server: AI assistants explore and query the databases of AmbesaSQL® Server, convert SQL from other engines and search the documentation. It only reads |
| [ambesasql-sample-database](https://github.com/ambesasql/ambesasql-sample-database) | A complete sample database, with realistic data of a fictitious company |
| [ambesasql-blazor-samples](https://github.com/ambesasql/ambesasql-blazor-samples) | AmbesaSQL® in Blazor WebAssembly: samples that run the engine inside the browser, with code that you can copy into your own applications |

## Private repositories

The engine and the server are private, but they are not a black box: your company can read their code before trusting them with its data.

| Repository | What you can read | Access |
|---|---|---|
| `ambesasql-engine` | The database engine: the SQL, the storage format, the transactions, the indexes and the encryption | [Request](mailto:info@ambesasql.com?subject=Access%20to%20the%20AmbesaSQL%20code%3A%20ambesasql-engine) |
| `ambesasql-server` | AmbesaSQL® Server, with Portunus and Estuario | [Request](mailto:info@ambesasql.com?subject=Access%20to%20the%20AmbesaSQL%20code%3A%20ambesasql-server) |
| `ambesasql-licensing` | How the licenses are checked | [Request](mailto:info@ambesasql.com?subject=Access%20to%20the%20AmbesaSQL%20code%3A%20ambesasql-licensing) |
| `ambesasql-users` | The users and their permissions | [Request](mailto:info@ambesasql.com?subject=Access%20to%20the%20AmbesaSQL%20code%3A%20ambesasql-users) |
| `ambesasql-gpu` | The calculations on the graphics card | [Request](mailto:info@ambesasql.com?subject=Access%20to%20the%20AmbesaSQL%20code%3A%20ambesasql-gpu) |
| `ambesasql-platforms` | The packages that join the engine with its storage and its cryptography: disk, memory and browser | [Request](mailto:info@ambesasql.com?subject=Access%20to%20the%20AmbesaSQL%20code%3A%20ambesasql-platforms) |
| `ambesasql-data-embedded` | The ADO.NET provider on the embedded engine | [Request](mailto:info@ambesasql.com?subject=Access%20to%20the%20AmbesaSQL%20code%3A%20ambesasql-data-embedded) |
| `ambesasql-tests` | The tests that check several repositories together, and the benchmarks | [Request](mailto:info@ambesasql.com?subject=Access%20to%20the%20AmbesaSQL%20code%3A%20ambesasql-tests) |
| `ambesasql-samples` | The sample applications, and the scripts behind the examples in the documentation | [Request](mailto:info@ambesasql.com?subject=Access%20to%20the%20AmbesaSQL%20code%3A%20ambesasql-samples) |

One request is for all of them:

- **€13, plus tax, for one year.** One payment opens all the private repositories, also the ones added during that year. If the request is rejected, the money is returned.
- **For companies and self-employed professionals**, with a signed confidentiality agreement.
- **To read and evaluate the code**, not to use, change or share it.

In your email, include the name of your company, its country and the GitHub account that will read the code.

## Experiments

| Repository | What it is |
|---|---|
| [ambesafiles](https://github.com/ambesasql/ambesafiles) | **AmbesaFiles**, a file system for millions of small files. It is at its very beginning: nothing of the file system is implemented yet, and it may be discarded |

Each repository has its own license.

© 2026 Sergi Ortiz Gómez
