
***
Problem statement:Setup a scalable and cost-effective solution to handle the data persistence layer for your application without worrying about server management, scalability, or maintenance.
End Goal:
To build a Serverless CRUD API using AWS Lambda, API Gateway, and DynamoDB, providing a scalable and cost-efficient solution for handling data operations for your application.


#Why serverless?
Scaliblity-easy to scale up or down on demand
Cost-Pay only for the execution times.

## Steps:
Set Up AWS DynamoDB:
* Create DynamoDB tables based on your defined data model.
* Set up primary and secondary indexes for efficient querying.
### ** Create Lambda Functions:
* Create Lambda functions for each CRUD operation (Create, Read, Update, Delete).
* Use appropriate programming languages (Node.js, Python, etc.) based on your preference.

Configure IAM Roles and Permissions:
Define IAM roles with the necessary permissions for your Lambda functions to access DynamoDB.
Follow the principle of least privilege to ensure security.

## **Set Up API Gateway:**
* Create an API in API Gateway to expose endpoints for your CRUD operations.
* Configure the API Gateway to trigger the corresponding Lambda functions for each endpoint.