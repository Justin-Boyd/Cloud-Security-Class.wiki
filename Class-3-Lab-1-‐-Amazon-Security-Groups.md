# Task 1: Create an ICMP Security Group

## Step 1

* Go to [https://aws.amazon.com](https://aws.amazon.com) and log in to your account.

## Step 2

* Navigate to the EC2 dashboard.

## Step 3

* In the EC2 dashboard, navigate to the running instances and start the instance by right-clicking it and selecting Start instance.
* Note: Make sure the instance is running. (This may take a few minutes.)

## Step 4

* In the search bar, type security groups and then select Security groups.

## Step 5

* Click Create security group.

## Step 6

* In the Create security group window, name the group and add a description.
* Then, in the Type dropdown menu, select ICMP - IPv4. Next, add My IP in the Source dropdown menu. Leave the description and tags empty. Click Create security group in the bottom-right corner.

## Step 7

* Check the EC2 instance to make sure the security group was added. 
* Go to the Running instances and select the server. Then go to the Security tab and look at the inbound rules.

## Step 8

* Click the Actions dropdown at the top-right corner to modify the security groups.
* Then add in the newly created group for ICMP from your IP address. Make sure to add the security group and click Save.

## Step 9

* Connect to the instance via RDP. Right-click on the instance and select Connect.
* In the window that appears, click Get password and upload the security key to get the password.
* Note: RDP was done in CLD-01.

## Step 10
* Click Connect in the Remote Desktop Connection window and insert the decrypted password to establish the connection.
* Click Yes when the unauthenticated connection warning appears.
* Leave the RDP connection open for the next task

# Task 2: Create an ICMPv4 Security Group

## Step 1

* Try to ping the instance from your host machine and notice it doesn’t get a response.
* The public IP of the instance can be viewed in the instances window.

## Step 2

* While connected to the instance via RDP, search for windows firewall with advanced security and open it.

## Step 3

* Navigate to Inbound Rules and click New Rule….

## Step 4

* In Rule Type, select Custom.

## Step 5

* In Program, select All programs.

## Step 6

* In Protocol and Ports, select the protocol type ICMPv4.

## Step 7

* In Scope, don’t change any options.

## Step 8

* In Action, don’t change any options.

## Step 9

* In Profile, don’t change any options.

## Step 10

* In Name, name the rule ICMPv4 allow and finish the configuration.

## Step 11

* Try to ping the instance again and notice that the ping now goes through to the public IP.

## Step 12

* Disconnect from the instance and stop it.