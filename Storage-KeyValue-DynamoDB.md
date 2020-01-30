# Using DynamoDB Storage in Scootr
The AWS driver currently supports DynamoDB as the primary database engine for key-value storage in the Scootr runtime library. This section contains links to helpful documentation for using the AWS SDK to interact with DynamoDB instances.

- [Node.js SDK](./Storage-KeyValue-DynamoDB-Nodejs)
- [Python SDK](./Storage-KeyValue-DynamoDB-Python)

## Reserved Keywords
[reserved-keywords]: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ReservedWords.html
[expression-names]: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ExpressionAttributeNames.html

DynamoDB has some [reserved keyewords][reserved-keywords] that cannot be used in attribute names and expressions as part of API calls. If you have a property name on an item in your collection that collides with one of these reserved keywords, you can use an [attribute expression name][expression-names] in its place.

Below is a JSON formatted example of using an attribute expression name in the parameters for updating an item that has the reserved keyword `name` as a property in DynamoDB:

```json
{
    "TableName": "",
    "Key": {
        "id": 1234
    },
    "UpdateExpression": "set #n = :n",
    "ExpressionAttributeNames": {
        "#n": "name"
    },
    "ExpressionAttributeValues": {
        ":n": "Alice"
    }
}
```