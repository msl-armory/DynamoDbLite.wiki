# Table operations

## Overview

DynamoDbLite supports the full lifecycle of DynamoDB table management: creation with key schemas and indexes, deletion, description, listing, and updates (GSI modifications). See [Working with Tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithTables.html) in the AWS docs.

## CreateTableAsync

Creates a new table with the specified key schema, attribute definitions, and optional indexes.

### Signatures

```csharp
Task<CreateTableResponse> CreateTableAsync(CreateTableRequest request, CancellationToken cancellationToken = default)

Task<CreateTableResponse> CreateTableAsync(
    string tableName,
    List<KeySchemaElement> keySchema,
    List<AttributeDefinition> attributeDefinitions,
    ProvisionedThroughput provisionedThroughput,
    CancellationToken cancellationToken = default)
```

### Parameters

- **TableName** (required) — name of the table to create
- **KeySchema** (required) — exactly one HASH key, optionally one RANGE key
- **AttributeDefinitions** (required) — type definitions for all key attributes (table + index keys)
- **ProvisionedThroughput** — read/write capacity (stored but not enforced; ignored when `BillingMode` is `PAY_PER_REQUEST`)
- **GlobalSecondaryIndexes** — up to 5 GSIs (see [Secondary indexes](Secondary-Indexes))
- **LocalSecondaryIndexes** — up to 5 LSIs (must share the table's partition key)
- **Tags** — up to 50 key-value tags (see [Tags and admin](Tags-and-Admin))

### Example

```csharp
await client.CreateTableAsync(new CreateTableRequest
{
    TableName = "Orders",
    KeySchema =
    [
        new KeySchemaElement { AttributeName = "CustomerId", KeyType = KeyType.HASH },
        new KeySchemaElement { AttributeName = "OrderId", KeyType = KeyType.RANGE }
    ],
    AttributeDefinitions =
    [
        new AttributeDefinition { AttributeName = "CustomerId", AttributeType = ScalarAttributeType.S },
        new AttributeDefinition { AttributeName = "OrderId", AttributeType = ScalarAttributeType.S }
    ],
    ProvisionedThroughput = new ProvisionedThroughput
    {
        ReadCapacityUnits = 5,
        WriteCapacityUnits = 5
    }
});
```

### Validation

- Table name must be 3–255 characters from `A-Z`, `a-z`, `0-9`, `_`, `-`, and `.`; otherwise the call throws `ValidationException`. Only `CreateTable` and `ImportTable` check the name up front. Other operations report a bad name only when no table has that name, so a table created before this rule stays reachable
- Key schema must have exactly one HASH key and at most one RANGE key
- All key attribute names must appear in `AttributeDefinitions`
- Attribute definitions must exactly cover all referenced key attributes (table + indexes)
- Duplicate table names throw `ResourceInUseException`
- GSI limit: 5 per table; LSI limit: 5 per table
- On a provisioned table, a `ProvisionedThroughput` must set both `ReadCapacityUnits` and `WriteCapacityUnits`, each at least 1. Each GSI's throughput follows the same rule. Otherwise the call throws `ValidationException` before anything is stored. The message is `Table read and write throughput must be at least 1, and cannot be null` for the table and `Global Secondary Index's read and write throughput must be at least 1, and cannot be null` for a GSI
- A `PAY_PER_REQUEST` table ignores any throughput passed, and `DescribeTable` reports 0/0

### Parity notes

- Table status is immediately `ACTIVE` (no `CREATING` phase)
- Provisioned throughput is stored but not enforced (no throttling)

## DeleteTableAsync

Deletes a table and all its data, indexes, TTL configuration, and tags.

### Signatures

```csharp
Task<DeleteTableResponse> DeleteTableAsync(DeleteTableRequest request, CancellationToken cancellationToken = default)
Task<DeleteTableResponse> DeleteTableAsync(string tableName, CancellationToken cancellationToken = default)
```

### Example

```csharp
await client.DeleteTableAsync("Orders");
```

### Behavior

- Deletes all items in the table
- Drops all index tables (GSI + LSI)
- Removes TTL configuration
- Removes all tags

### Exceptions

- Throws `ResourceNotFoundException` if the table doesn't exist

### Parity notes

- Deletion is synchronous — the table is gone before the call returns. The response carries `TableStatus.DELETING` to satisfy the `DeleteTableResponse` contract; no polling is needed.

## DescribeTableAsync

Returns metadata about a table including key schema, indexes, item count, and size.

### Signatures

```csharp
Task<DescribeTableResponse> DescribeTableAsync(DescribeTableRequest request, CancellationToken cancellationToken = default)
Task<DescribeTableResponse> DescribeTableAsync(string tableName, CancellationToken cancellationToken = default)
```

### Example

```csharp
var response = await client.DescribeTableAsync("Orders");
var description = response.Table;

Console.WriteLine(description.TableName);       // "Orders"
Console.WriteLine(description.TableStatus);      // ACTIVE
Console.WriteLine(description.ItemCount);        // current item count
Console.WriteLine(description.TableSizeBytes);   // sum of item_json lengths
Console.WriteLine(description.TableArn);         // arn:aws:dynamodb:local:000000000000:table/Orders
```

### Returned fields

| Field | Description |
|---|---|
| `TableName` | Table name |
| `TableStatus` | Always `ACTIVE` |
| `KeySchema` | Partition and sort key definitions |
| `AttributeDefinitions` | Attribute type definitions |
| `ProvisionedThroughput` | Stored read and write capacity (0/0 for on-demand tables); `NumberOfDecreasesToday` is 0; `LastIncreaseDateTime` and `LastDecreaseDateTime` are omitted |
| `CreationDateTime` | When the table was created |
| `ItemCount` | Exact count (updated on every write) |
| `TableSizeBytes` | Sum of JSON payload lengths |
| `TableArn` | `arn:aws:dynamodb:local:000000000000:table/{name}` |
| `GlobalSecondaryIndexes` | GSI descriptions (if any) |
| `LocalSecondaryIndexes` | LSI descriptions (if any) |

### Exceptions

- Throws `ResourceNotFoundException` if the table doesn't exist

### Parity notes

- `ItemCount` and `TableSizeBytes` are exact (DynamoDB updates these approximately every 6 hours)
- `TableArn` uses a local format with account `000000000000`

## ListTablesAsync

Returns table names with optional pagination.

### Signatures

```csharp
Task<ListTablesResponse> ListTablesAsync(CancellationToken cancellationToken = default)
Task<ListTablesResponse> ListTablesAsync(string exclusiveStartTableName, CancellationToken cancellationToken = default)
Task<ListTablesResponse> ListTablesAsync(string exclusiveStartTableName, int? limit, CancellationToken cancellationToken = default)
Task<ListTablesResponse> ListTablesAsync(int? limit, CancellationToken cancellationToken = default)
Task<ListTablesResponse> ListTablesAsync(ListTablesRequest request, CancellationToken cancellationToken = default)
```

### Example

```csharp
// List all tables
var response = await client.ListTablesAsync();
foreach (var name in response.TableNames)
    Console.WriteLine(name);

// Paginate with limit
var allTables = new List<string>();
var page = await client.ListTablesAsync(new ListTablesRequest { Limit = 10 });
allTables.AddRange(page.TableNames);

while (page.LastEvaluatedTableName is not null)
{
    page = await client.ListTablesAsync(page.LastEvaluatedTableName, 10);
    allTables.AddRange(page.TableNames);
}

foreach (var name in allTables)
    Console.WriteLine(name);
```

### Parity notes

- Default limit is 100 (matches DynamoDB)
- Tables are returned in alphabetical order

## UpdateTableAsync

Modifies an existing table. Supports GSI creation (with backfill) and GSI deletion. Provisioned-throughput updates are accepted and discarded, so `DescribeTable` keeps reporting the original values ([#213](https://github.com/msl-armory/DynamoDbLite/issues/213)).

### Signatures

```csharp
Task<UpdateTableResponse> UpdateTableAsync(UpdateTableRequest request, CancellationToken cancellationToken = default)
Task<UpdateTableResponse> UpdateTableAsync(string tableName, ProvisionedThroughput throughput, CancellationToken cancellationToken = default)
```

### Example: Add a GSI

```csharp
await client.UpdateTableAsync(new UpdateTableRequest
{
    TableName = "Orders",
    AttributeDefinitions =
    [
        new AttributeDefinition { AttributeName = "CustomerId", AttributeType = ScalarAttributeType.S },
        new AttributeDefinition { AttributeName = "OrderId", AttributeType = ScalarAttributeType.S },
        new AttributeDefinition { AttributeName = "Status", AttributeType = ScalarAttributeType.S }
    ],
    GlobalSecondaryIndexUpdates =
    [
        new GlobalSecondaryIndexUpdate
        {
            Create = new CreateGlobalSecondaryIndexAction
            {
                IndexName = "StatusIndex",
                KeySchema =
                [
                    new KeySchemaElement { AttributeName = "Status", KeyType = KeyType.HASH }
                ],
                Projection = new Projection { ProjectionType = ProjectionType.ALL }
            }
        }
    ]
});
```

### Example: Delete a GSI

```csharp
await client.UpdateTableAsync(new UpdateTableRequest
{
    TableName = "Orders",
    GlobalSecondaryIndexUpdates =
    [
        new GlobalSecondaryIndexUpdate
        {
            Delete = new DeleteGlobalSecondaryIndexAction { IndexName = "StatusIndex" }
        }
    ]
});
```

### Behavior

- **GSI Create**: creates the index table and backfills all existing items synchronously
- **GSI Delete**: drops the index table and updates metadata
- **Throughput Update**: accepted and discarded; the stored capacity does not change

### Exceptions

- Throws `ResourceNotFoundException` if the table doesn't exist
- Throws `AmazonDynamoDBException` with `ErrorCode` `ValidationException` and message `Nothing to update` if the request sets no update field. `AttributeDefinitions` alone is not an update, nor is an empty `GlobalSecondaryIndexUpdates` list. The table lookup runs first, so a missing table still throws `ResourceNotFoundException`
- Throws `ValidationException` `Update global secondary index action is null` if a `GlobalSecondaryIndexUpdate` sets none of `Create`, `Update`, or `Delete`; no GSI change is applied
- On a provisioned table, a GSI `Create` whose `ProvisionedThroughput` lacks a capacity value or sets one below 1 throws `ValidationException` `Global Secondary Index's read and write throughput must be at least 1, and cannot be null`; no GSI change is applied
- The `UpdateTableAsync(string, ProvisionedThroughput)` overload runs the same checks, so a null throughput throws `Nothing to update`
- Throws `AmazonDynamoDBException` for invalid GSI operations: creating a duplicate index name, exceeding the per-table limit of 5 GSIs, referencing a key attribute not present in `AttributeDefinitions`, or deleting an index that doesn't exist

### Parity notes

- GSI creation is synchronous (no `CREATING` status transition)
- Backfill happens immediately within the same call
- LSIs must be defined at table creation (matches DynamoDB)

## Next steps

- [Item operations](Item-Operations) — reading and writing data
- [Secondary indexes](Secondary-Indexes) — adding GSIs and LSIs
