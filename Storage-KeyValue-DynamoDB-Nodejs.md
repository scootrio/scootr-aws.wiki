# Node.js SDK for AWS DynamoDB
[Node.js SDK]: https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html
[async/await]: https://javascript.info/async-await

The Node.js SDK for AWS is automatically included in your deployment package when building Node.js applications. To use it, simply add a `require` statement at the top of your compute instance code:

```js
const AWS = require('aws-sdk');
```

You can create a new instance of the DynamoDB Document Client to interact with DynamoDB from your compute instance.

```js
const client = new AWS.DynamoDB.DocumentClient();
```

Below are some simple examples of using the client to interact with DynamoDB. You can find [a more exhaustive documentation of the SDK][Node.js SDK] provided by Amazon online. The examples below use the [async/await] syntax of JavaScript per the ES8 (ES2017) specification.

All of the examples assume that the reference to the storage instance in the Scootr runtime library is named `StorageReferenceName`.

### Creating An Entry
You can add a new entry to DynamoDB using the `put` method:

```js
const client = new AWS.DynamoDB.DocumentClient();

const params = {
    TableName: process.env.StorageReferenceName,
    Item: {
        // Item specific properties go here
    }
};

try {
    const result = await client.put(params).promise();
} catch(err) {
    console.error(err);
}
```

### Getting An Entry
You can retrieve a single entry using the `get` method:

```js
const client = new AWS.DynamoDB.DocumentClient();

const params = {
    TableName: process.env.StorageConnectionName,
    Key: {
        'KeyName': 'value'
    }
};

try {
    const result = await client.get(params).promise();
} catch(err) {
    console.error(err);
}
```

The resulting entry will be available as the `Item` property of the response.


### Getting All Entries
You can retrieve all of the entries from the database using the `scan` method:

```js
const client = new AWS.DynamoDB.DocumentClient();

const params = {
    TableName: process.env.StorageConnectionName
};

try {
    const result = await client.scan(params).promise();
} catch(err) {
    console.error(err);
}
```

The resulting entries will be available as the `Items` property of the response.

### Updating An Entry
You can update an existing entry in the database using the `update` method:

```js
const client = new AWS.DynamoDB.DocumentClient();

const params = {
    TableName: process.env.StorageConnectionName,
    Key: {
        'keyName': 'value'
    },
    UpdateExpression: 'set prop1 = :v1, prop2 = :v2',
    ExpressionAttributeValues: {
        ':v1': 'value1',
        ':v2': 'value2'
    }
};

try {
    const result = await client.update(params).promise();
} catch(err) {
    console.error(err);
}
```

### Deleting An Entry
You can delete an existing entry in the database using the `delete` method:

```js
const client = new AWS.DynamoDB.DocumentClient();

const params = {
    TableName: process.env.StorageConnectionName,
    Key: {
        'KeyName': 'value'
    }
};

try {
    const result = await client.delete(params).promise();
} catch(err) {
    console.error(err);
}
```