# Tags and admin

DynamoDbLite implements three administrative surfaces: resource tagging, endpoint and limit discovery, and local file-backed export and import.

## Tags

DynamoDbLite supports resource tagging on tables, matching the DynamoDB tag API. See [Tagging for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Tagging.html) in the AWS docs.

### TagResourceAsync

Adds or overwrites tags on a table.

```csharp
await client.TagResourceAsync(new TagResourceRequest
{
    ResourceArn = "arn:aws:dynamodb:local:000000000000:table/Users",
    Tags =
    [
        new Tag { Key = "Environment", Value = "development" },
        new Tag { Key = "Team", Value = "backend" }
    ]
});
```

### UntagResourceAsync

Removes tags by key.

```csharp
await client.UntagResourceAsync(new UntagResourceRequest
{
    ResourceArn = "arn:aws:dynamodb:local:000000000000:table/Users",
    TagKeys = ["Environment"]
});
```

### ListTagsOfResourceAsync

Lists all tags on a table. All tags are returned in a single response.

```csharp
var response = await client.ListTagsOfResourceAsync(new ListTagsOfResourceRequest
{
    ResourceArn = "arn:aws:dynamodb:local:000000000000:table/Users"
});

foreach (var tag in response.Tags)
    Console.WriteLine($"{tag.Key} = {tag.Value}");
```

### Tags on CreateTable

Tags can be set during table creation:

```csharp
await client.CreateTableAsync(new CreateTableRequest
{
    TableName = "Users",
    // ... key schema, attribute definitions ...
    Tags =
    [
        new Tag { Key = "Project", Value = "MyApp" }
    ]
});
```

### ARN format

DynamoDbLite uses the format `arn:aws:dynamodb:local:000000000000:table/{tableName}`. The table name is extracted from the last segment after `/`.

### Validation

- Maximum 50 tags per resource
- Tag key maximum length: 128 characters
- Tag value maximum length: 256 characters

### Cleanup

Tags are automatically deleted when a table is deleted.

## Endpoints and limits

### DescribeEndpointsAsync

Returns a mock endpoint for local use.

```csharp
var response = await client.DescribeEndpointsAsync(new DescribeEndpointsRequest());
// response.Endpoints[0].Address = "dynamodb.localhost"
// response.Endpoints[0].CachePeriodInMinutes = 1440
```

### DescribeLimitsAsync

Returns hardcoded capacity limits.

```csharp
var response = await client.DescribeLimitsAsync(new DescribeLimitsRequest());
// response.AccountMaxReadCapacityUnits = 80,000
// response.AccountMaxWriteCapacityUnits = 80,000
// response.TableMaxReadCapacityUnits = 40,000
// response.TableMaxWriteCapacityUnits = 40,000
```

### DetermineServiceOperationEndpoint

Returns a static localhost endpoint.

```csharp
var endpoint = client.DetermineServiceOperationEndpoint(request);
// endpoint.URL = "http://dynamodb.localhost"
```

## Export and import

DynamoDbLite supports local file-backed export and import in `DYNAMODB_JSON` format. Both run to completion before their call returns. The responses still report `IN_PROGRESS` to match the API shape, so a caller that polls `DescribeExportAsync` or `DescribeImportAsync` sees the terminal status on its first poll.

### ExportTableToPointInTimeAsync

Exports all items from a table to local files.

```csharp
var response = await client.ExportTableToPointInTimeAsync(
    new ExportTableToPointInTimeRequest
    {
        TableArn = "arn:aws:dynamodb:local:000000000000:table/Users",
        S3Bucket = "/tmp/exports",
        S3Prefix = "my-export",
        ExportFormat = ExportFormat.DYNAMODB_JSON
    });

Console.WriteLine(response.ExportDescription.ExportArn);
Console.WriteLine(response.ExportDescription.ExportStatus); // IN_PROGRESS
```

**File layout:**
```
{s3Bucket}/{s3Prefix}/AWSDynamoDB/{exportId}/
  manifest-summary.json
  data/
    00000000.json
    00000001.json
    ...
```

If `S3Prefix` is omitted or empty, the layout becomes `{s3Bucket}/AWSDynamoDB/{exportId}/`.

Each data file contains one JSON object per line: `{"Item":{...dynamodb json...}}`

Files are split at 10,000 items each.

### DescribeExportAsync

Check the status of an export.

```csharp
var status = await client.DescribeExportAsync(new DescribeExportRequest
{
    ExportArn = exportArn
});
Console.WriteLine(status.ExportDescription.ExportStatus); // COMPLETED or FAILED
Console.WriteLine(status.ExportDescription.ItemCount);
```

### ListExportsAsync

List exports, optionally filtered by table ARN.

```csharp
var response = await client.ListExportsAsync(new ListExportsRequest
{
    TableArn = "arn:aws:dynamodb:local:000000000000:table/Users"
});
```

### ImportTableAsync

Creates a table and imports items from local files.

```csharp
var response = await client.ImportTableAsync(new ImportTableRequest
{
    S3BucketSource = new S3BucketSource
    {
        S3Bucket = "/tmp/exports",
        S3KeyPrefix = "my-export"
    },
    InputFormat = InputFormat.DYNAMODB_JSON,
    InputCompressionType = InputCompressionType.NONE, // DynamoDbLite exports are uncompressed
    TableCreationParameters = new TableCreationParameters
    {
        TableName = "UsersImported",
        KeySchema =
        [
            new KeySchemaElement { AttributeName = "UserId", KeyType = KeyType.HASH }
        ],
        AttributeDefinitions =
        [
            new AttributeDefinition { AttributeName = "UserId", AttributeType = ScalarAttributeType.S }
        ]
    }
});
```

The table is created, the import is recorded, and the items are loaded before the call returns. The table name must follow the [naming rule](Table-Operations#validation), checked before anything is created. `TableCreationParameters`, including `BillingMode`, follows the `CreateTable` [throughput rules](Table-Operations#validation), also checked before anything is created. If the table already exists, or a concurrent request creates it first, the call throws `ResourceInUseException` and records no import.

`InputCompressionType` accepts `GZIP`, `ZSTD`, and `NONE`, as in AWS; unset means `NONE`. Any other value throws `AmazonDynamoDBException` with `ErrorCode` `ValidationException` before the table or the import record is created. A DynamoDbLite export writes uncompressed `.json` files, so you import it as `NONE`. A real DynamoDB export writes `.json.gz` files, so you import it as `GZIP`.

Every file in each export's `data/` directory is read, as AWS reads every object under the prefix. A stray file there is read like any data file: its valid DynamoDB JSON lines import, and each other line counts as an invalid item. Hidden files and dot-files are skipped.

An invalid item is logged, counted, and skipped, and the import continues. An item is invalid when its line isn't JSON, isn't an object, has no `Item`, or holds a malformed or repeated attribute. An item that `PutItem` rejects with `ValidationException` is also invalid. Examples are a missing key, a malformed number key, a mistyped table or index key, and any other broken [item rule](Item-Operations#item-validation). Only items that fail with `ValidationException` are skipped. If any item is skipped, the import ends with:

- `ImportStatus` `FAILED`
- `FailureCode` `ItemValidationError`
- `FailureMessage` "Some of the items failed validation checks and were not imported. Please check CloudWatch error logs for more details."
- `ErrorCount`, `ImportedItemCount`, `ProcessedItemCount`, and `ProcessedSizeBytes` reported

As in AWS, the table and the items that imported are kept. Each skipped item is logged with the import ARN, the data file, and the line number, in place of the CloudWatch error log.

A file that can't be read as its declared compression stops that file only. The rest of it is skipped, it counts as one error, and the import continues with the next file. This covers a compressed file imported as `NONE`, a file in a different compression than declared, and a corrupt compressed file. The import ends `FAILED` with `ItemValidationError`, and `FailureMessage` names the first such file and its compression after the AWS text.

Any other failure, such as a store write error, ends the import `FAILED` with `FailureCode` `INTERNAL_ERROR` and records the counts reached before it.

A complete GZIP file, single- or multi-member, always imports in full. A truncated GZIP file ends without an error, because .NET's `GZipStream` reports none for a truncated stream ([#192](https://github.com/msl-armory/DynamoDbLite/issues/192)). If its decompressed content ends exactly on a line break, the import ends `COMPLETED` without the items after the cut. Otherwise the cut-off last line counts as an invalid item. A truncated ZSTD file is skipped from the cut as an unreadable file.

### DescribeImportAsync / ListImportsAsync

Check import status and list imports:

```csharp
var status = await client.DescribeImportAsync(new DescribeImportRequest
{
    ImportArn = importArn
});
Console.WriteLine(status.ImportTableDescription.ImportStatus);
Console.WriteLine(status.ImportTableDescription.ImportedItemCount);
```

## Parity notes

**Tags**

- Standalone tag operations (`TagResourceAsync`, `UntagResourceAsync`, `ListTagsOfResourceAsync`) require the table to exist (throws `ResourceNotFoundException` otherwise). This does not apply to tags passed into `CreateTableAsync`, which tags the table as part of creating it.

**Endpoints and limits**

- Endpoint and capacity-limit queries return static mock values, since there's no real service behind it.

**Export and import**

- Files are written to and read from the **local filesystem** (not S3)
- Only `DYNAMODB_JSON` format is supported (ION is not implemented)
- Export writes uncompressed `.json` data files; real DynamoDB writes GZIP `.json.gz` files
- Import reads GZIP, ZSTD, or uncompressed data files, as real DynamoDB does
- Export and import complete inline; their latency lands on the caller, where real DynamoDB would return first and finish server-side
- Both report `IN_PROGRESS` in their initial response, and `DescribeExportAsync` / `DescribeImportAsync` report the terminal status on the first poll

## Next steps

- [Storage architecture](Storage-Architecture) — SQLite schema, concurrency, expression engine
- [API parity](API-Parity) — full compatibility matrix
