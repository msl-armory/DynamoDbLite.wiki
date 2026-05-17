![DynamoDbLite](https://raw.githubusercontent.com/marklauter/DynamoDbLite/main/images/ddblite.png)
![MSL Armory](https://raw.githubusercontent.com/marklauter/DynamoDbLite/main/images/msl.armory.small.png "MSL Armory")

# DynamoDbLite

*Another weapon from the MSL Armory*

A lightweight, in-process implementation of `IAmazonDynamoDB` backed by SQLite — for local development, testing, and offline-capable apps. See the [AWS DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/) for DynamoDB concepts.

## Why DynamoDbLite?

- **No AWS credentials needed** — develop and test without internet connectivity
- **Fast testing** — in-memory or file-based SQLite, no network round-trips
- **Zero cost** — no DynamoDB provisioned capacity charges during development
- **Drop-in replacement** — implements the `IAmazonDynamoDB` interface (see [API Parity](API-Parity) for the supported surface)

## Feature summary

| Category | Status |
|---|---|
| [Table Operations](Table-Operations) | Supported |
| [Item CRUD](Item-Operations) (Put, Get, Delete, Update) | Supported |
| [Query and Scan](Query-and-Scan) | Supported |
| [Batch Operations](Batch-Operations) (BatchGet, BatchWrite) | Supported |
| [Transactions](Transactions) (TransactWrite, TransactGet) | Supported |
| [Secondary Indexes](Secondary-Indexes) (GSI, LSI) | Supported |
| [TTL](TTL) | Supported |
| [Tags](Tags-and-Admin) | Supported |
| [Export / Import](Tags-and-Admin#export--import) | Supported |
| [Endpoints & Limits](Tags-and-Admin#endpoints--limits) | Stubbed (hardcoded values) |
| Backup & Restore | Out of scope |
| Global Tables | Out of scope |
| Kinesis Streams | Out of scope |
| PartiQL | Out of scope |

See [API Parity](API-Parity) for a detailed compatibility matrix.

## Quick start

```csharp
using DynamoDbLite;

// File-based
using var fileClient = new DynamoDbClient(new DynamoDbLiteOptions(
    "Data Source=myapp.db"));

// In-memory (give the Data Source a unique name per logical database)
using var memoryClient = new DynamoDbClient(new DynamoDbLiteOptions(
    $"Data Source=app_{Guid.NewGuid():N};Mode=Memory;Cache=Shared"));
```

For dependency injection, use the `AddDynamoDbLite` extension:

```csharp
services.AddDynamoDbLite(o => o.WithConnectionString("Data Source=myapp.db"));
```

See [DI and Configuration](DI-and-Configuration) for the full surface and [Getting Started](Getting-Started) for the setup walkthrough including the in-memory test-isolation foot-gun.

## Getting started

- [Getting Started](Getting-Started) — installation, configuration, first steps
- [Tutorial](Tutorial) — hands-on walkthrough building a bookmarks store

## Reference

- [Table Operations](Table-Operations) — CreateTable, DeleteTable, DescribeTable, ListTables, UpdateTable
- [Item Operations](Item-Operations) — PutItem, GetItem, DeleteItem, UpdateItem
- [Query and Scan](Query-and-Scan) — KeyConditionExpression, FilterExpression, pagination
- [Batch Operations](Batch-Operations) — BatchGetItem, BatchWriteItem
- [Transactions](Transactions) — TransactWriteItems, TransactGetItems
- [Secondary Indexes](Secondary-Indexes) — GSI, LSI, projection types
- [TTL](TTL) — Time to Live configuration and behavior
- [Tags and Admin](Tags-and-Admin) — tags, endpoints, limits, export/import
- [DI and Configuration](DI-and-Configuration) — `AddDynamoDbLite`, options builder, validation, exceptions
- [API Parity](API-Parity) — compatibility matrix and behavioral differences
- [FAQ](FAQ) — recurring questions and gotchas

## Recipes

- [DynamoDBContext for tests](Recipe-DynamoDbContext-For-Tests) — POCO mapping with the AWS SDK's `DynamoDBContext`
- [xUnit per-test isolation](Recipe-Xunit-Per-Test-Isolation) — per-test factories, class fixtures, file-based cleanup
- [ASP.NET Core integration test fixture](Recipe-Aspnet-Integration-Test-Fixture) — `WebApplicationFactory` with a DynamoDbLite-backed `IAmazonDynamoDB`
- [Migrating tests off DynamoDB Local](Recipe-Migrate-From-Dynamodb-Local) — drop the container, keep the test surface

## Internals

- [Storage Architecture](Storage-Architecture) — SQLite schema, concurrency, class hierarchy
- [Expression Engine](Expression-Engine) — tokenizer, parsers, AST, evaluators
