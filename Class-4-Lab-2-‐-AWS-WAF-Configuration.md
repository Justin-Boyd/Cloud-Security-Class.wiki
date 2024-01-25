# Task 1: Configure an S3 Bucket

## Step 1

* Go to [https://aws.amazon.com](https://aws.amazon.com) and log in to your account.

## Step 2

* Navigate to S3 under Storage services.

## Step 3

* In the S3 buckets page, click Create bucket.

## Step 4

*  Give the bucket a name and click Next.
* Notes:
  * Since buckets can be shared globally, their names must be unique.
  * Don’t select values in the other fields.
  * They must also be all lowercase


## Step 5

* Leave the Object Ownership the same. 

## Step 6

* The Block Public Access is going to be opened. Select the checkbox acknowledging that it will become public.

## Step 7

* Leave the bucket versioning as disabled and the rest will be default settings.

## Step 8

* At the bottom, click Create bucket. 

## Step 9

* Click the name of the newly created bucket to access its page

## Step 10

* Click Upload to start uploading files to the bucket.

## Step 11

* Click Add files and select the provided file index.html to upload. At the end of the process, click Upload. Note: Can also drag and drop the file.

## Step 12

* Verify the file was uploaded. 

# Task 2: CloudFront Configuration

## Step 1

* Return to the AWS management console and navigate to the CloudFront service under Networking & Content Delivery.

## Step 2

* Click Create distribution to start working with AWS CloudFront.

## Step 3

* Enter the distribution’s origin domain name. Then, at the bottom of the page, fill in the default root object with the name of the file uploaded to the index.html bucket and click Create distribution.
* Note: The origin domain name must match the name of the bucket created in the previous task.

## Step 4

* Verify the distribution was created and remember the domain name for later use.
* Note: It will take some time for the distribution to change its status to Deployed.

# Task 3: WAF Configuration

## Step 1

* Make sure your EC2 instance is running.

## Step 2

* Return to the AWS management console and navigate to the WAF & Shield service under Security, Identity, & Compliance.

## Step 3

* Switch the view to AWS WAF Classic.

## Step 4

* Navigate to the IP addresses in the menu on the left to create an IP address to match a condition. Then, click Create condition.

## Step 5

* Name the condition Allowed-IP, set the region to Global (CloudFront), and set the IP address to the public IP of the EC2 server. Click Add IP address or range and then click Create.
* Note: The IP address of the EC2 server appears in the EC2 dashboard.

## Step 6

* Verify the IP match condition was created. Navigate to Web ACLs in the menu on the left to create a firewall rule.

## Step 7

* Click Create web ACL.

## Step 8

* Name the ACL AllowMe and set the CloudFront distribution as the resource for association. Click Next to continue.
* Note: The CloudFront resource name should appear when you click in the field.

## Step 9

* In the Create conditions window, note the previously created Allow IP condition is listed. Scroll down to the bottom of the page and click Next.

## Step 10

* In the Create rules window, click Create rule. Name the new rule AllowMeRule and assign the Regular rule type. Under Add conditions, select does, originate from an IP address in, and Allow-IP. Then, click Create.

## Step 11

* In the Create rules window set the rule’s action to Allow and select Block all requests that don’t match any rules. Then, click Review and create.

## Step 12

* Verify the ACL configuration and click Confirm and create.

# Task 4: Verify WAF

## Step 1

* Connect to your EC2 instance via RDP (as you did in Class 1 Lab 1 - AWS Instance Setup, Task 4).

## Step 2

* Open Internet Explorer by clicking its icon at the bottom. When prompted for security settings, select Don’t use recommended settings and click OK. Make sure to copy the link from CloudFront found in Networking & Content Delivery.

## Step 3

* Browse to the domain address of CloudFront, select Continue to prompt when website content is blocked, click Add, and then click Add again in the window that appears.

## Step 4

* In your personal computer, browse to the same address. You will notice that access is blocked due to the operation of the configured WAF.

## Step 5

* Disconnect from the RDP connection.

## Step 6

* Make sure to stop the EC2 instance. Also, terminate (delete) the instance, since this is the last lab of the course.

## Step 7

* To delete the S3 bucket, navigate to the S3 service, select the bucket, and click Delete.

## Step 8

*  To delete the CloudFront distribution, navigate to the service, disable the distribution, and delete it.
* Note: The process of disabling the distribution may take up to 15 minutes.

## Step 9

* Navigate to the WAF & Shield service and click the AllowMe ACL. Click the Rules tab and then click Edit web ACL. Remove the rule and update the ACL.

## Step 10

* Click Rules in the menu on the left. Open and click AllowMeRule, click Edit rule, remove the IP address, and update it.

## Step 11

* Select AllowMeRule and click Delete.

## Step 12

* Navigate to IP addresses in the menu on the left. Click Allowed-IP and then click Delete. Note the IP address and delete it. Make sure Allowed-IP is selected and click Delete.

## Step 13

* Navigate back to Web ACLs and delete the AllowMe ACL.