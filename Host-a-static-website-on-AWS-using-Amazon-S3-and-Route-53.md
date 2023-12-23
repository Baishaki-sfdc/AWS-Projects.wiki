## Project Goal:
Host a static website on AWS by deploying the website on Amazon S3, Serving the website contents with Amazon CloudFront to improve website speed, reliability, cost-effectiveness, security, and using Amazon Route53 to route traffic to the CloudFront distribution serving your website contents.

## AWS Services used:
S3,Route 53,CloudFront
## Overview:
Host static website on s3.<br>
Create a Route53 Hosted Zone which routes traffic from our domain to the S3.<br>
Connect the S3 Website to the Custom Domain Name using Route53.<br>
Add CloudFront in between Route53 and S3.<br>
Use Cloud Front for caching content at Edge.

## Steps:
Creating an S3 Bucket for Static Website Hosting.<br>
Uploading Website Content to S3  <br>
Configuring S3 Bucket Permissions for Website Access <br>
Enabling Static Website Hosting on S3 <br>
Configuring CloudFront Distributions for Website Delivery <br>
Configuring Route53 for DNS Management 



