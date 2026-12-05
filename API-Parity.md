# API parity

## Overview

DynamoDbLite implements the `IAmazonDynamoDB` interface from AWSSDK.DynamoDBv2. See the [DynamoDB API Reference](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/) for the full AWS API specification.

The **Status** column in each matrix table uses these labels:

- **Supported** — implemented with behavior that matches DynamoDB, except where the notes or [behavioral differences](#behavioral-differences) say otherwise.
- **Partial** — implemented for common cases; some fields or modes are accepted but ignored, or no-op.
- **Stubbed** — returns a fixed placeholder response so calls don't fail, but does no real work.
- **Out of scope** — not implemented; the method throws `NotSupportedException`.

## Operation support matrix

### Table management

| Operation | Status | Notes |
|---|---|---|
| `CreateTableAsync` | **Supported** | Immediate ACTIVE status |
| `DeleteTableAsync` | **Supported** | Synchronous deletion |
| `DescribeTableAsync` | **Supported** | Exact item count and size |
| `ListTablesAsync` | **Supported** | All overloads |
| `UpdateTableAsync` | **Partial** | GSI create/delete; throughput and billing-mode changes accepted but no-op; other UpdateTable fields silently ignored. A request with nothing to update throws `ValidationException` "Nothing to update", as does the `(string, ProvisionedThroughput)` overload with a null throughput. See [Table operations](Table-Operations#updatetableasync) |

### Item CRUD

| Operation | Status | Notes |
|---|---|---|
| `PutItemAsync` | **Supported** | ConditionExpression, ReturnValues (ALL_OLD) |
| `GetItemAsync` | **Supported** | ProjectionExpression, ConsistentRead (no-op) |
| `DeleteItemAsync` | **Supported** | ConditionExpression, ReturnValues (ALL_OLD) |
| `UpdateItemAsync` | **Supported** | All UpdateExpression clauses, all ReturnValues modes |

### Query and scan

| Operation | Status | Notes |
|---|---|---|
| `QueryAsync` | **Supported** | KeyConditionExpression, FilterExpression, pagination, index queries |
| `ScanAsync` | **Supported** | FilterExpression, pagination, index scans, legacy overloads |

### Batch operations

| Operation | Status | Notes |
|---|---|---|
| `BatchGetItemAsync` | **Supported** | Multi-table, ProjectionExpression per table |
| `BatchWriteItemAsync` | **Supported** | Mixed put/delete, duplicate detection |

### Transactions

| Operation | Status | Notes |
|---|---|---|
| `TransactWriteItemsAsync` | **Supported** | All action types, idempotency tokens |
| `TransactGetItemsAsync` | **Supported** | Multi-table, ProjectionExpression |

### Secondary indexes

| Feature | Status | Notes |
|---|---|---|
| GSI at table creation | **Supported** | Up to 5 (DynamoDB allows up to 20) |
| LSI at table creation | **Supported** | Up to 5 |
| GSI via UpdateTable | **Supported** | With immediate backfill |
| GSI deletion | **Supported** | |
| Projection types (ALL, KEYS_ONLY, INCLUDE) | **Supported** | |
| Sparse indexes | **Supported** | |
| `ConsistentRead=true` on GSI | **Supported** | Throws `AmazonDynamoDBException`, matching DynamoDB's rejection of strongly-consistent reads on GSIs |

### TTL

| Operation | Status | Notes |
|---|---|---|
| `UpdateTimeToLiveAsync` | **Supported** | Enable/disable; enabling immediately backfills existing items' TTL epoch |
| `DescribeTimeToLiveAsync` | **Supported** | |

### Tags

| Operation | Status | Notes |
|---|---|---|
| `TagResourceAsync` | **Supported** | |
| `UntagResourceAsync` | **Supported** | |
| `ListTagsOfResourceAsync` | **Supported** | |

### Admin and endpoints

| Operation | Status | Notes |
|---|---|---|
| `DescribeEndpointsAsync` | **Stubbed** | Returns `dynamodb.localhost` |
| `DescribeLimitsAsync` | **Stubbed** | Returns hardcoded limits (account: 80,000 R/W; table: 40,000 R/W) |
| `DetermineServiceOperationEndpoint` | **Stubbed** | Returns `http://dynamodb.localhost` |
| `Paginators` | **Supported** | All eight surfaces. Single-use, matching the SDK — see [pagination](#pagination) |

### Export and import

| Operation | Status | Notes |
|---|---|---|
| `ExportTableToPointInTimeAsync` | **Supported** | Local filesystem via `S3Bucket` field (treated as a directory path); DYNAMODB_JSON only; uncompressed `.json` data files |
| `DescribeExportAsync` | **Supported** | |
| `ListExportsAsync` | **Supported** | |
| `ImportTableAsync` | **Supported** | Local filesystem via `S3BucketSource.S3Bucket` field (treated as a directory path); DYNAMODB_JSON only; GZIP, ZSTD, or no compression — see [import](Tags-and-Admin#importtableasync) |
| `DescribeImportAsync` | **Supported** | |
| `ListImportsAsync` | **Supported** | |

### Out of scope

These operations are meaningless for an in-process embedded emulator and will not be implemented. Every method below throws `NotSupportedException`.

Backup and restore:

- `CreateBackupAsync`
- `DeleteBackupAsync`
- `DescribeBackupAsync`
- `DescribeContinuousBackupsAsync`
- `ListBackupsAsync`
- `RestoreTableFromBackupAsync`
- `RestoreTableToPointInTimeAsync`
- `UpdateContinuousBackupsAsync`

Global tables and replication:

- `CreateGlobalTableAsync`
- `DescribeGlobalTableAsync`
- `DescribeGlobalTableSettingsAsync`
- `DescribeTableReplicaAutoScalingAsync`
- `ListGlobalTablesAsync`
- `UpdateGlobalTableAsync`
- `UpdateGlobalTableSettingsAsync`
- `UpdateTableReplicaAutoScalingAsync`

Kinesis streaming:

- `DescribeKinesisStreamingDestinationAsync`
- `DisableKinesisStreamingDestinationAsync`
- `EnableKinesisStreamingDestinationAsync`
- `UpdateKinesisStreamingDestinationAsync`

PartiQL:

- `BatchExecuteStatementAsync`
- `ExecuteStatementAsync`
- `ExecuteTransactionAsync`

Contributor insights:

- `DescribeContributorInsightsAsync`
- `ListContributorInsightsAsync`
- `UpdateContributorInsightsAsync`

Resource policies:

- `DeleteResourcePolicyAsync`
- `GetResourcePolicyAsync`
- `PutResourcePolicyAsync`

Vector search:

- `SearchVectorsAsync` — vector similarity search needs an approximate-nearest-neighbor index and configurable distance functions (`COSINE`, `EUCLIDEAN`, `DOT_PRODUCT`), which SQLite has no analog for. Added to `IAmazonDynamoDB` in AWSSDK.DynamoDBv2 4.0.103.

Bulk operations:

- `CancelBulkOperationAsync`
- `DescribeBulkOperationAsync`
- `ListBulkOperationsAsync`
- `StartBulkPutItemsAsync`

A bulk operation is a server-side job that reads items from S3 and writes them to an existing table. The describe, list, and cancel calls track that job while it runs. DynamoDbLite does no work after a call returns, so there is no running job to describe or cancel. Added to `IAmazonDynamoDB` in AWSSDK.DynamoDBv2 4.1.0.

## Pagination

`client.Paginators` returns a factory covering all eight paged operations: `Scan`, `Query`, `ListTables`, `BatchGetItem`, `ListExports`, `ListImports`, `ListContributorInsights`, and `ListBulkOperations`.

```csharp
await foreach (var page in client.Paginators.Scan(request).Responses)
{
    foreach (var item in page.Items)
    {
        // ...
    }
}
```

`ListTables` also exposes `TableNames`, which flattens table names across pages.

Three behaviors match the AWS SDK:

- **Paginators are single-use.** Enumerating one twice throws `InvalidOperationException`. Consumption is marked when enumeration begins, so abandoning partway still consumes. For `ListTables`, `Responses` and `TableNames` are two views of one paginator — enumerating either consumes both. Call the factory again for a fresh paginator.
- **Construction issues no call.** Building a paginator does no work, including on a disposed client. Failures surface on first enumeration.
- **The request is the cursor.** The paginator writes continuation tokens onto the request instance you supply, so that instance is spent once it has backed an enumeration. Reusing it for a later paginator resumes where the previous one stopped. Construct a fresh request instead.

`ListContributorInsights` and `ListBulkOperations` are out of scope, so enumerating either throws `NotSupportedException`. The paginators themselves still construct.

### Delivery guarantees

Enumerating a paginator to completion returns every record the unpaged call returns, each exactly once. No record is duplicated across pages and none is skipped.

This holds for `ListExports` and `ListImports` even when several records share a `start_time`. Those two sort by `start_time`, which is not unique, so their continuation token pages on `(start_time, arn)` — the arn is unique, which makes the pair a total order and the paging exactly-once regardless of ties.

A page that exactly fills your `Limit` and exhausts the results ends the enumeration. `Scan` and `Query` are the exception: they can yield a final page with no items, because `LastEvaluatedKey` is returned whenever the number of evaluated items equals `Limit`. See [query and scan](Query-and-Scan#pagination) for that behavior.

## Validation errors

A request that fails validation throws `AmazonDynamoDBException` with `ErrorCode` `"ValidationException"`, `ErrorType` `Sender`, and `StatusCode` 400, matching DynamoDB. The message is DynamoDB's own, for example `1 validation error detected: Value null at 'item' failed to satisfy constraint: Member must not be null`. This covers:

- missing required members
- table names that break the naming rule (see [Table operations](Table-Operations#validation))
- expression syntax errors, such as `Invalid UpdateExpression: Syntax error; ...`
- undefined expression attribute names and values
- arithmetic and `list_append` operands of the wrong type
- provisioned throughput with a missing capacity value or one below 1 (see [Table operations](Table-Operations#validation))
- a `Query` with neither `KeyConditionExpression` nor `KeyConditions`
- a legacy condition with an unsupported comparison operator
- an item that breaks an item rule (see [Item operations](Item-Operations#item-validation))

A null request object still throws `ArgumentNullException`, and an out-of-scope method still throws `NotSupportedException`.

## Behavioral differences

| Behavior | DynamoDB | DynamoDbLite |
|---|---|---|
| **Table status transitions** | CREATING → ACTIVE → DELETING | Immediately ACTIVE; synchronous deletion |
| **GSI creation** | CREATING status, eventual backfill | Synchronous backfill, immediately ACTIVE |
| **Provisioned throughput** | Enforced; throttling on exceeded capacity | Stored but not enforced; no throttling |
| **Consumed capacity** | Tracked and returned | Not tracked |
| **ConsistentRead** | Eventually vs strongly consistent | All reads are strongly consistent (SQLite) |
| **TTL deletion** | Items deleted ~48 hours after expiry; may still appear in reads | Items filtered at read time; the reclamation sweep runs inline on the read path at most once per table per 60s, so a table that is never read never reclaims expired rows |
| **TTL enable/disable** | Can take up to 1 hour | Immediate |
| **Item count / table size** | Updated approximately every 6 hours | Updated on every write (exact) |
| **Table ARN** | Region-specific, real account ID | `arn:aws:dynamodb:local:000000000000:table/{name}` |
| **Export/Import** | S3-based | Local filesystem (the `S3Bucket` field is reused as a directory path) |
| **Export/Import timing** | Continues server-side after the response | Runs inline; the response still reports `IN_PROGRESS`, and the first `Describe` poll reports the terminal status |
| **Export/Import format** | DYNAMODB_JSON and ION | DYNAMODB_JSON only |
| **Export compression** | GZIP data files (`.json.gz`) | Uncompressed data files (`.json`) |
| **Parallel scan** | Supports segments for parallelism | Segments honored but applied post-retrieval — partitions results, does not reduce per-call work; `Limit` counts pre-segmentation |
| **Idempotency token** | Persisted server-side | In-memory cache with 10-minute TTL |
| **UnprocessedKeys/Items** | May return unprocessed items under throttling | Always empty (all items processed) |
| **Auto-scaling** | Adjusts throughput based on load | Not applicable |
| **Encryption** | At-rest and in-transit encryption | Not applicable (local storage) |
| **Point-in-time recovery** | Continuous backups | Out of scope |
| **DynamoDB Streams** | Change data capture | Out of scope |
| **Global tables** | Multi-region replication | Out of scope |

## Known limitations

- **Parallel scan caveats** — `TotalSegments` / `Segment` partition results post-retrieval. Each segment returns disjoint items, but segmentation does not reduce per-call work, and `Limit` applies to the pre-segmentation row count.
- **Connection strings** — must follow Microsoft.Data.Sqlite format
- **Export and import target the local filesystem** — the `S3Bucket` field is treated as a directory path. The operations do real work and round-trip data, but they do not talk to S3, so IAM, bucket policies, and cross-account access have no analog.
- **Truncated GZIP import** — a truncated GZIP data file whose decompressed content ends exactly on a line break imports as `COMPLETED` without the items after the cut. See [import](Tags-and-Admin#importtableasync) and [#192](https://github.com/marklauter/DynamoDbLite/issues/192).

## See also

- [Query and scan](Query-and-Scan) — pagination and parallel-scan behavior.
- [Secondary indexes](Secondary-Indexes) — GSI and LSI support and limits.
- [TTL](TTL) — read-time filtering and the reclamation sweep.
- [Concurrency](Concurrency) — strongly consistent reads and writer serialization.
