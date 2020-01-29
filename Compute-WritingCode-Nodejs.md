# Writing Code for the Node.js Runtime
[aws-lambda-nodejs]: https://docs.aws.amazon.com/lambda/latest/dg/nodejs-prog-model-handler.html

The Scootr AWS Driver uses AWS Lambda to deploy compute resources to the cloud. As such, the code you write will need to conform to the [API specified by the AWS Lambda services][aws-lambda-nodejs]. Generally speaking, how you write your handler will depend on the event triggering your handler and on any resource references you may be using. However, most handlers written in Node.js will adhere to the following format:

```js
'use strict';

async function handler(event, context) {
    // Business logic for handling the event goes here.
    //
    // You can optionally return a value that will be handled depending on
    // the type of event that triggered the lambda function.
    console.log('Hello, world!');
}

module.exports = handler;
```

> **NOTE:** The use of `console` logging functions inside the handler will log the provided arguments to the lambda functions CloudWatch Log Group.

## Handling HTTP Events
[aws-lambda-apigateway]: https://docs.aws.amazon.com/lambda/latest/dg/with-on-demand-https.html

The most common type of event used to trigger a compute resource in Scootr is the HTTP event. In AWS, this event maps to an API Gateway endpoint.

### The Request
The JavaScript object below is a simplified example of what the `event` parameter might look like for a `POST` request to the `/users/{id}` endpoint (where the value of `123` is used as the `id` URL path parameter):

```js
const event = {
    httpMethod: 'POST',
    path: '/users/123',

    // Parameters from the URL
    pathParameters: {
        id: '123'
    },

    // Empty in this case
    queryStringParameters: {},

    // The raw request body. If the Content-Type of the request is 
    // 'application/json', this would be a JSON formatted string
    body: '',

    // Key-value pairs of HTTP headers and their values
    headers: { ... },
};
```

To learn more about these and other properties on the `event` parameter passed to the handler function, [see the documentation for using AWS Lambda with API Gateway][aws-lambda-apigateway].

### The Response
[aws-lambda-apigateway-response]: https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html#api-gateway-simple-proxy-for-lambda-output-format

When responding to an API Gateway event, you will use the following general response format:

```js
'use strict';

async function handler(event, context) {
    // Do something with the event here. Then, return a result
    // that will get sent as the HTTP response to the request.
    return {
        statusCode: 200,
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({ message: 'Hello, world!' })
    };
}

module.exports = handler;
```

For more information about the response object, see [the response format for API Gateway Lambda integrations][aws-lambda-apigateway-response].
