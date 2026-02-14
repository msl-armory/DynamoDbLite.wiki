# Item Operations

## Overview

DynamoDbLite supports the four core item operations: Put, Get, Delete, and Update. All operations support [expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.html) (condition, projection, update) and expression attribute name/value substitution. See [Working with Items](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html) in the AWS docs.

## PutItemAsync

Writes an item to a table. If an item with the same key already exists, it is replaced.

### Signatures

```csharp
Task<PutItemResponse> PutItemAsync(PutItemRequest request, CancellationToken ct = default)
Task<PutItemResponse> PutItemAsync(string tableName, Dictionary<string, AttributeValue> item, CancellationToken ct = default)
Task<PutItemResponse> PutItemAsync(string tableName, Dictionary<string, AttributeValue> item, ReturnValue returnValues, CancellationToken ct = default)
```

### Parameters

- **TableName** (required) — target table
- **Item** (required) — the item to write (must include all key attributes)
- **ConditionExpression** — condition that must be true for the put to succeed
- **ExpressionAttributeNames** — name substitutions (`#name` placeholders)
- **ExpressionAttributeValues** — value substitutions (`:value` placeholders)
- **ReturnValues** — `NONE` (default) or `ALL_OLD` (returns the previous item)

### Example

```csharp
// Simple put
await client.PutItemAsync("Users", new Dictionary<string, AttributeValue>
{
    ["UserId"] = new() { S = "user-123" },
    ["Name"] = new() { S = "Alice" }
});

// Conditional put (only if item doesn't exist)
await client.PutItemAsync(new PutItemRequest
{
    TableName = "Users",
    Item = new Dictionary<string, AttributeValue>
    {
        ["UserId"] = new() { S = "user-123" },
        ["Name"] = new() { S = "Alice" }
    },
    ConditionExpression = "attribute_not_exists(UserId)"
});

// Put with ALL_OLD return
var response = await client.PutItemAsync(new PutItemRequest
{
    TableName = "Users",
    Item = new Dictionary<string, AttributeValue>
    {
        ["UserId"] = new() { S = "user-123" },
        ["Name"] = new() { S = "Bob" }
    },
    ReturnValues = ReturnValue.ALL_OLD
});
// response.Attributes contains the previous item (if any)
```

### Exceptions

- `ResourceNotFoundException` — table doesn't exist
- `ConditionalCheckFailedException` — condition expression evaluated to false

## GetItemAsync

Retrieves a single item by its primary key.

### Signatures

```csharp
Task<GetItemResponse> GetItemAsync(GetItemRequest request, CancellationToken ct = default)
Task<GetItemResponse> GetItemAsync(string tableName, Dictionary<string, AttributeValue> key, CancellationToken ct = default)
Task<GetItemResponse> GetItemAsync(string tableName, Dictionary<string, AttributeValue> key, bool? consistentRead, CancellationToken ct = default)
```

### Parameters

- **TableName** (required) — target table
- **Key** (required) — the primary key of the item to retrieve
- **ProjectionExpression** — comma-separated list of attributes to return
- **ExpressionAttributeNames** — name substitutions for reserved words
- **ConsistentRead** — accepted but has no effect (all reads are consistent)

### Example

```csharp
var response = await client.GetItemAsync(new GetItemRequest
{
    TableName = "Users",
    Key = new Dictionary<string, AttributeValue>
    {
        ["UserId"] = new() { S = "user-123" }
    },
    ProjectionExpression = "#n, Age",
    ExpressionAttributeNames = new Dictionary<string, string>
    {
        ["#n"] = "Name"
    }
});

if (response.IsItemSet)
    Console.WriteLine(response.Item["Name"].S);
```

### Parity Notes

- `ConsistentRead` is accepted but all reads are strongly consistent by default (SQLite provides this naturally)
- TTL-expired items are filtered out at read time

## DeleteItemAsync

Deletes a single item by its primary key.

### Signatures

```csharp
Task<DeleteItemResponse> DeleteItemAsync(DeleteItemRequest request, CancellationToken ct = default)
Task<DeleteItemResponse> DeleteItemAsync(string tableName, Dictionary<string, AttributeValue> key, CancellationToken ct = default)
Task<DeleteItemResponse> DeleteItemAsync(string tableName, Dictionary<string, AttributeValue> key, ReturnValue returnValues, CancellationToken ct = default)
```

### Parameters

- **TableName** (required) — target table
- **Key** (required) — the primary key of the item to delete
- **ConditionExpression** — condition that must be true for the delete to succeed
- **ExpressionAttributeNames** / **ExpressionAttributeValues** — expression substitutions
- **ReturnValues** — `NONE` (default) or `ALL_OLD`

### Example

```csharp
// Conditional delete
var response = await client.DeleteItemAsync(new DeleteItemRequest
{
    TableName = "Users",
    Key = new Dictionary<string, AttributeValue>
    {
        ["UserId"] = new() { S = "user-123" }
    },
    ConditionExpression = "#s = :status",
    ExpressionAttributeNames = new Dictionary<string, string> { ["#s"] = "Status" },
    ExpressionAttributeValues = new Dictionary<string, AttributeValue>
    {
        [":status"] = new() { S = "inactive" }
    },
    ReturnValues = ReturnValue.ALL_OLD
});
```

### Exceptions

- `ResourceNotFoundException` — table doesn't exist
- `ConditionalCheckFailedException` — condition expression evaluated to false

## UpdateItemAsync

Updates attributes of an existing item, or creates a new item if it doesn't exist (upsert behavior).

### Signatures

```csharp
Task<UpdateItemResponse> UpdateItemAsync(UpdateItemRequest request, CancellationToken ct = default)
Task<UpdateItemResponse> UpdateItemAsync(string tableName, Dictionary<string, AttributeValue> key, Dictionary<string, AttributeValueUpdate> attributeUpdates, CancellationToken ct = default)
Task<UpdateItemResponse> UpdateItemAsync(string tableName, Dictionary<string, AttributeValue> key, Dictionary<string, AttributeValueUpdate> attributeUpdates, ReturnValue returnValues, CancellationToken ct = default)
```

### Parameters

- **TableName** (required) — target table
- **Key** (required) — the primary key of the item to update
- **UpdateExpression** — expression describing the update (preferred)
- **ConditionExpression** — condition that must be true for the update to succeed
- **ExpressionAttributeNames** / **ExpressionAttributeValues** — expression substitutions
- **ReturnValues** — `NONE`, `ALL_OLD`, `ALL_NEW`, `UPDATED_OLD`, or `UPDATED_NEW`
- **AttributeUpdates** — legacy API (converted to UpdateExpression internally)

### UpdateExpression Clauses

| Clause | Syntax | Description |
|---|---|---|
| `SET` | `SET #a = :val, #b = :val2` | Set attribute values |
| `REMOVE` | `REMOVE #a, #b` | Remove attributes |
| `ADD` | `ADD #counter :increment` | Add to number or set |
| `DELETE` | `DELETE #stringSet :subset` | Remove elements from a set |

### Example

```csharp
// SET and REMOVE in one expression
var response = await client.UpdateItemAsync(new UpdateItemRequest
{
    TableName = "Users",
    Key = new Dictionary<string, AttributeValue>
    {
        ["UserId"] = new() { S = "user-123" }
    },
    UpdateExpression = "SET #n = :name, Age = :age REMOVE OldField",
    ExpressionAttributeNames = new Dictionary<string, string> { ["#n"] = "Name" },
    ExpressionAttributeValues = new Dictionary<string, AttributeValue>
    {
        [":name"] = new() { S = "Alice Updated" },
        [":age"] = new() { N = "31" }
    },
    ReturnValues = ReturnValue.ALL_NEW
});
// response.Attributes contains the full updated item
```

### ReturnValues Modes

| Mode | Returns |
|---|---|
| `NONE` | Nothing |
| `ALL_OLD` | The entire item before the update |
| `ALL_NEW` | The entire item after the update |
| `UPDATED_OLD` | Only the modified attributes, with their old values |
| `UPDATED_NEW` | Only the modified attributes, with their new values |

### Validation

- Key attributes cannot be modified via UpdateExpression (throws `AmazonDynamoDBException`)

### Exceptions

- `ResourceNotFoundException` — table doesn't exist
- `ConditionalCheckFailedException` — condition expression evaluated to false
- `AmazonDynamoDBException` — attempting to update a key attribute

## Expression Attribute Substitution

All operations that accept expressions support name and value substitution:

```csharp
// Use #name for reserved words or special characters
ExpressionAttributeNames = new Dictionary<string, string>
{
    ["#s"] = "Status",      // "Status" might be a reserved word
    ["#d"] = "Data.Nested"  // dots in attribute names
};

// Use :value for literal values
ExpressionAttributeValues = new Dictionary<string, AttributeValue>
{
    [":active"] = new() { S = "active" },
    [":threshold"] = new() { N = "100" }
};
```

## Supported Condition Expression Functions

| Function | Example |
|---|---|
| `attribute_exists(path)` | `attribute_exists(Email)` |
| `attribute_not_exists(path)` | `attribute_not_exists(DeletedAt)` |
| `begins_with(path, substr)` | `begins_with(Name, :prefix)` |
| `contains(path, operand)` | `contains(Tags, :tag)` |
| `size(path)` | `size(Items) > :limit` |
| `attribute_type(path, type)` | `attribute_type(Age, :type)` |

## Supported Condition Expression Operators

| Operator | Example |
|---|---|
| `=`, `<>`, `<`, `<=`, `>`, `>=` | `Age >= :min` |
| `BETWEEN ... AND ...` | `Age BETWEEN :min AND :max` |
| `IN` | `Status IN (:a, :b, :c)` |
| `AND`, `OR`, `NOT` | `#a = :x AND #b > :y` |

## Next Steps

- [Query and Scan](Query-and-Scan) — querying by key conditions and scanning
- [Batch Operations](Batch-Operations) — reading and writing multiple items
