![MSL Armory](https://raw.githubusercontent.com/msl-armory/DynamoDbLite/main/images/msl.armory.small.png "MSL Armory")

# DynamoDbLite

*Another weapon from the MSL Armory*

An in-process implementation of `IAmazonDynamoDB` backed by SQLite — for local development, testing, and offline-capable apps. See the [AWS DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/) for DynamoDB concepts.

## Why DynamoDbLite?

- **No AWS credentials needed** — develop and test without internet connectivity
- **Fast testing** — in-memory or file-backed SQLite, no network round-trips
- **Zero cost** — no DynamoDB provisioned capacity charges during development
- **Drop-in replacement** — implements the `IAmazonDynamoDB` interface (see [API parity](API-Parity) for the supported surface)

## Feature summary

| Category | Status |
|---|---|
| [Table operations](Table-Operations) | Supported |
| [Item CRUD](Item-Operations) (Put, Get, Delete, Update) | Supported |
| [Query and scan](Query-and-Scan) | Supported |
| [Batch operations](Batch-Operations) (BatchGet, BatchWrite) | Supported |
| [Transactions](Transactions) (TransactWrite, TransactGet) | Supported |
| [Secondary indexes](Secondary-Indexes) (GSI, LSI) | Supported |
| [TTL](TTL) | Supported |
| [Tags](Tags-and-Admin) | Supported |
| [Export / Import](Tags-and-Admin#export--import) | Supported |
| [Endpoints & Limits](Tags-and-Admin#endpoints--limits) | Stubbed (hardcoded values) |
| Backup & Restore | Out of scope |
| Global Tables | Out of scope |
| Kinesis Streams | Out of scope |
| PartiQL | Out of scope |
| Vector search | Out of scope |
| Bulk operations (StartBulkPutItems) | Out of scope |

See [API parity](API-Parity) for a detailed compatibility matrix.

## Quick start

```shell
dotnet add package MSL.DynamoDbLite
```

```csharp
using DynamoDbLite;

// File-backed
using var fileClient = new DynamoDbClient(new DynamoDbLiteOptions(
    "Data Source=myapp.db"));

// In-memory (give the Data Source a unique name per logical database)
using var memoryClient = new DynamoDbClient(new DynamoDbLiteOptions(
    $"Data Source=app_{Guid.NewGuid():N};Mode=Memory;Cache=Shared"));
```

For dependency injection, use the `AddDynamoDbLite` extension:

```csharp
using DynamoDbLite;

services.AddDynamoDbLite(o => o.WithConnectionString("Data Source=myapp.db"));
```

See [DI and configuration](DI-and-Configuration) for the full surface and [Getting started](Getting-Started) for the setup walkthrough including the in-memory test-isolation foot-gun.

## Getting started

- [Getting started](Getting-Started) — installation, configuration, first steps
- [Tutorial](Tutorial) — hands-on walkthrough building a bookmarks store

## Reference

- [Table operations](Table-Operations) — CreateTable, DeleteTable, DescribeTable, ListTables, UpdateTable
- [Item operations](Item-Operations) — PutItem, GetItem, DeleteItem, UpdateItem
- [Query and scan](Query-and-Scan) — KeyConditionExpression, FilterExpression, pagination
- [Batch operations](Batch-Operations) — BatchGetItem, BatchWriteItem
- [Transactions](Transactions) — TransactWriteItems, TransactGetItems
- [Secondary indexes](Secondary-Indexes) — GSI, LSI, projection types
- [TTL](TTL) — Time to Live configuration and behavior
- [Tags and admin](Tags-and-Admin) — tags, endpoints, limits, export/import
- [DI and configuration](DI-and-Configuration) — `AddDynamoDbLite`, options builder, validation, exceptions
- [Concurrency](Concurrency) — writer serialization and tuning the wait under contention
- [Performance](Performance) — WAL, batching, and the file-backed tuning knobs
- [API parity](API-Parity) — compatibility matrix and behavioral differences
- [FAQ](FAQ) — recurring questions and gotchas

## Recipes

- [DynamoDBContext for tests](Recipe-DynamoDbContext-For-Tests) — POCO mapping with the AWS SDK's `DynamoDBContext`
- [xUnit per-test isolation](Recipe-Xunit-Per-Test-Isolation) — per-test factories, class fixtures, file-backed cleanup
- [ASP.NET Core integration test fixture](Recipe-Aspnet-Integration-Test-Fixture) — `WebApplicationFactory` with a DynamoDbLite-backed `IAmazonDynamoDB`
- [Migrating tests off DynamoDB Local](Recipe-Migrate-From-Dynamodb-Local) — drop the container, keep the test surface

## Internals

- [Storage architecture](Storage-Architecture) — SQLite schema, concurrency, class hierarchy
- [Expression engine](Expression-Engine) — tokenizer, parsers, AST, evaluators
