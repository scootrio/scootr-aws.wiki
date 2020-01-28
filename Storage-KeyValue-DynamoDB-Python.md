# Python SDK for AWS DynamoDB
[Python SDK]: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb.html
[supported types]: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/customizations/dynamodb.html#ref-valid-dynamodb-types

The Python SDK for interacting with DynamoDB is available automatically in your deployment. The primary SDK for Python is the [Boto 3][Python SDK] AWS SDK. To use it, simply add an `import` statement at the top of your compute instance code:

```python
import boto3
```

You can grab an instance of the DynamoDB SDK client using the `resource` method. You can access a specific table by using the `Table` method on the SDK client instance. The table name is provided by the Scootr runtime library in the environment as the name of the reference connection our compute instance to the storage instance. In the example below, we are assuming we have named our reference `StorageReferenceName`:

```python
import os

client = boto3.resource('dynamodb')
table = client.Table(os.getenv('StorageReferenceName'))
```

Below are some examples of using the Python SDK to interact with DynamoDB. If you are interested, there is also [a more comprehensive documentation][Python SDK] of the API online. An important thing to take note of, however, is that the Boto 3 SDK doesn't provide much documentation on error handling. However, you can catch exceptions of the type `ClientError` that results when a request fails by importing the `botocore.exceptions.ClientError` type:

```python
from botocore.exceptions import ClientError
```

This `ClientError` type will be used in the examples below.

> **Note:** Some data types in Python are not support natively by the SDK. Check out the documentation for [a list of supported types][supported types]

### Creating An Item
You can add a new item to DynamoDB using the `put_item` method:

```python
try:
    response = table.put_item(
        Item={
            # Item properties go here as key-value pairs in the dictionary
        }
    )
except ClientError as e:
    print(e)
```

### Getting An Item
You can get an existing item from DynamoDB using the `get_item` method:

```python
try:
    response = table.get_item(
    Key={
        'key_name': 'value'
    }
)

    item = response['Item']
except ClientError as e:
    print(e)
```

### Getting All Items
You can get all items in the DynamoDB table using the `scan` method:

```python
try:
    response = table.scan()

    items = response['Items']
except ClientError as e:
    print(e)
```

### Updating An Item
You can update a single existing item in DynamoDB using the `update_item` method:

```python
try:
    response = table.update_item(
        Key={
            'key_name': 'value'
        },
        UpdateExpression='set prop1 = :v1, prop2 = :v2',
        ExpressionAttributeValues={
            ':v1': 'value1',
            ':v2': 'value2'
        }
    )
except ClientError as e:
    print(e)
```

### Deleting An Item
You can delete an existing item in DynamoDB using the `delete_item` method:

```python
try:
    response = table.delete_item(
        Key={
            'key_name': 'value'
        }
    )
except ClientError as e:
    print(e)
```
