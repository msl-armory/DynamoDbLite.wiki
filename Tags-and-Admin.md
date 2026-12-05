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

The table is created and every item loaded before the call returns.

`InputCompressionType` accepts `GZIP`, `ZSTD`, and `NONE`, as in AWS; unset means `NONE`. Any other value throws `AmazonDynamoDBException` with `ErrorCode` `ValidationException` before the table or the import record is created. A DynamoDbLite export writes uncompressed `.json` files, so you import it as `NONE`. A real DynamoDB export writes `.json.gz` files, so you import it as `GZIP`.

Every file in each export's `data/` directory is read, as AWS reads every object under the prefix. A stray file there fails the import unless its content is valid DynamoDB JSON lines, in which case its items are imported. Hidden files and dot-files are skipped.

A file that can't be read fails the import: `ImportStatus` is `FAILED`, `FailureCode` is `INTERNAL_ERROR`, and `FailureMessage` names the file and the declared compression. This covers a file in a different compression than declared, a compressed file imported as `NONE`, and a corrupt file.

A complete GZIP file, single- or multi-member, always imports in full. A truncated GZIP file whose decompressed content ends exactly on a line break imports as `COMPLETED` without the items after the cut. .NET's `GZipStream` reports no error for a truncated stream ([#192](https://github.com/marklauter/DynamoDbLite/issues/192)). A cut anywhere else fails the import. A truncated ZSTD file always fails the import.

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
