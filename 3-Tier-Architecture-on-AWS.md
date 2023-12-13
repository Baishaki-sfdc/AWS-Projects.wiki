**Problem Statement**:A small business application is facing scalability and reliability issues with its current architecture. The monolithic structure of the application makes it difficult to scale components independently, resulting in performance bottlenecks during peak usage periods. Additionally, the lack of high availability poses a risk of downtime, impacting the customer experience. To address these challenges, the organization has decided to migrate to a three-tier architecture on AWS to achieve better scalability, fault tolerance, and maintainability.

***

Scenario: website and an application server that both hosted on an Amazon Elastic Compute Cloud (Amazon EC2) instance. You have customer data that is stored on a backend database that you want to keep private. You want to use Amazon VPC to set up a VPC that meets the following requirements:
web server, application server and database server must be in separate subnets.
* The first address of your network must be 10.0.0.0. Each subnet must have 256 total IPv4 addresses.
* Your customers must always be able to access your web server.
* Your application server must accept traffic only from your web server.
* Your DB server must accept traffic only from the application server.
* Your application and database server must be able to acc
***
ess the internet to make patch updates.
* Your architecture must be highly available and highly scalable.
* Your design must adheres to the five pillars of a well-architected architecture.

Create a VPC named (Project VPC) in the (N. Virginia) region.
The web and app tiers are hosted in two availability zones (Create private subnets for each tier is recommended) Use Multi AZ DB deployment.
Use the following script for the web and application tier with Amazon Linux 2 as AMI: