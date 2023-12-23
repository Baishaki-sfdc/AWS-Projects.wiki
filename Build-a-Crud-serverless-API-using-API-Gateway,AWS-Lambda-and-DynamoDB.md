
# Problem statement:
Setup a scalable and cost-effective solution to handle the data persistence layer for your application without worrying about server management, scalability, or maintenance.
End Goal:
To build a Serverless CRUD API using AWS Lambda, API Gateway, and DynamoDB, providing a scalable and cost-efficient solution for handling data operations for your application.

# Why serverless?
* Scalibility-easy to scale up or down on demand.The serverless architecture automatically scales with demand, ensuring your application can handle varying workloads.
* Cost Efficiency-Pay only for the compute resources consumed during function execution, with no upfront costs or idle capacity.
* High Availability: AWS Lambda and DynamoDB are designed for high availability, providing a reliable solution for your application.


***
## AWS Services used:
API Gateway,Lambda,DynamoDb
#  STEPS:
## Set Up AWS DynamoDB:
* Create DynamoDB tables based on your defined data model.
* Set up primary and secondary indexes for efficient querying.
## Create Lambda Functions:
* Create Lambda functions for each CRUD operation (Create, Read, Update, Delete).
* Use appropriate programming languages (Node.js, Python, etc.) based on your preference.

## Configure IAM Roles and Permissions:
* Define IAM roles with the necessary permissions for your Lambda functions to access DynamoDB.
* Follow the principle of least privilege to ensure security.

## **Set Up API Gateway:**
* Create an API in API Gateway to expose endpoints for your CRUD operations.
* Configure the API Gateway to trigger the corresponding Lambda functions for each endpoint.



## Implement Lambda Integration with API Gateway:
* Connect each endpoint in API Gateway to the corresponding Lambda function.
* Define request and response mappings to transform data between API Gateway and Lambda.

## Enable CORS (Cross-Origin Resource Sharing):

* Configure CORS settings in API Gateway to allow your client-side application to make requests to the API from a different domain.

## Deploy to AWS:

* Deploy your Lambda functions and API Gateway configuration to AWS.
* Make sure to update the necessary environment-specific configurations.

##  Monitor and Optimize:
* Set up CloudWatch Alarms and Logs to monitor the performance of your Lambda functions and API Gateway.
* Continuously optimize your functions and configurations based on usage patterns.

# LAMBDA CODE

`const AWS = require("aws-sdk");
const dynamo = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event, context) => {
  let body;
  let statusCode = 200;
  const headers = {
    "Content-Type": "application/json"
  };

  try {
    
    console.info("event data: " + JSON.stringify(event))
    
    switch (event.httpMethod + " " + event.resource) {
      
      
      //Delete a single item by id
      case "DELETE /items/{id}":
        await dynamo
          .delete({
            TableName: "product-inventory",
            Key: {
              id: event.pathParameters.id
            }
          })
          .promise();
        body = `Deleted item ${event.pathParameters.id}`;
        break;
        
      //Get a single item by id  
      case "GET /items/{id}":
        body = await dynamo
          .get({
            TableName: "product-inventory",
            Key: {
              id: event.pathParameters.id
            }
          })
          .promise();
        break;
        
      //Get all items in the table  
      case "GET /items":
        body = await dynamo.scan({ TableName: "product-inventory" }).promise();
        break;
        
      //Put a single item in the table  
      case "PUT /items":
        let requestJSON = JSON.parse(event.body);
        await dynamo
          .put({
            TableName: "product-inventory",
            Item: {
              id: requestJSON.id,
              price: requestJSON.price,
              name: requestJSON.name
            }
          })
          .promise();
        body = `Put item ${requestJSON.id}`;
        break;
        
        
      //If no route found output message with all even   
      default:
        throw new Error(`Unsupported route: "${event.httpMethod + " " + event.resource + " - EVENT: " + JSON.stringify(event)}"`);
    }
  } catch (err) {
    statusCode = 400;
    body = err.message;
  } finally {
    body = JSON.stringify(body);
  }

  return {
    statusCode,
    body,
    headers
  };
};`