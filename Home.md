![DynamoDbLite Logo](https://raw.githubusercontent.com/marklauter/DynamoDbLite/refs/heads/main/images/dynamodblite-logo-2.png)

# DynamoDbLite

A lightweight, in-process implementation of `IAmazonDynamoDB` backed by SQLite — for local development, testing, and offline-capable apps. See the [AWS DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/) for DynamoDB concepts.

## Why DynamoDbLite?

- **No AWS credentials needed** — develop and test without internet connectivity
- **Fast testing** — in-memory or file-based SQLite, no network round-trips
- **Zero cost** — no DynamoDB provisioned capacity charges during development
- **Drop-in replacement** — implements the `IAmazonDynamoDB` interface (see [API Parity](API-Parity) for unsupported operations)

## Feature Summary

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
| [Endpoints & Limits](Tags-and-Admin#endpoints--limits) | Stubbed (mock values) |
| Backup & Restore | Not Implemented |
| Global Tables | Not Implemented |
| Kinesis Streams | Not Implemented |
| PartiQL | Not Implemented |

See [API Parity](API-Parity) for a detailed compatibility matrix.

## Quick Start

```csharp
using DynamoDbLite;

// Default: named shared-memory SQLite database (shared across instances in the same process)
var client = new DynamoDbClient();

// Or with a file-based database
var client = new DynamoDbClient(new DynamoDbLiteOptions("Data Source=myapp.db"));
```

For dependency injection, use the `DynamoDbLite.DependencyInjection` package. Both an explicit options object and an `IConfiguration` section are supported:

```csharp
// With explicit options
services.AddDynamoDbLite(new DynamoDbLiteOptions("Data Source=myapp.db"));

// Or bind from IConfiguration (default section name "DynamoDbLiteOptions")
services.AddDynamoDbLite(builder.Configuration);
```

See [Getting Started](Getting-Started) for full setup details.

## API reference

- [Getting Started](Getting-Started) — installation, configuration, first steps
- [Table Operations](Table-Operations) — CreateTable, DeleteTable, DescribeTable, ListTables, UpdateTable
- [Item Operations](Item-Operations) — PutItem, GetItem, DeleteItem, UpdateItem
- [Query and Scan](Query-and-Scan) — KeyConditionExpression, FilterExpression, pagination
- [Batch Operations](Batch-Operations) — BatchGetItem, BatchWriteItem
- [Transactions](Transactions) — TransactWriteItems, TransactGetItems
- [Secondary Indexes](Secondary-Indexes) — GSI, LSI, projection types
- [TTL](TTL) — Time to Live configuration and behavior
- [Tags and Admin](Tags-and-Admin) — tags, endpoints, limits, export/import

## Advanced

- [Storage Architecture](Storage-Architecture) — SQLite schema, concurrency, class hierarchy
- [Expression Engine](Expression-Engine) — tokenizer, parsers, AST, evaluators
- [API Parity](API-Parity) — compatibility matrix and behavioral differences
