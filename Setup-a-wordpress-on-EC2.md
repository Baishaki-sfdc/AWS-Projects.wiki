## Launch an Amazon Linux 2 AMI Instance:
select the Amazon Linux 2 AMI (HVM) - Kernel 5.10

## Add User Data Script:The script includes commands to install the required packages, configure the web server (Apache), set up the database (MariaDB), and download the WordPress files.

'''
#!/bin/bash

# variables
DB_NAME="wordpress_db"            # Name of the database
DB_USER="sriwp_dbuser"            # Database username
DB_PASSWORD="9867awsways@29"      # Database password



'''
## Access website :
Once the instance is launched, note down the EC2 public IP address associated with it.
Open a web browser and enter the EC2 public IP address. You should see the WordPress installation page.
eg: http://public-ip

## Complete Wordpress setup

## Customize and Design:

    Now that your WordPress website is up and running

