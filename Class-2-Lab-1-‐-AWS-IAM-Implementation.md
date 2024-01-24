# Task 1: Create AWS Account Groups

## Step 1

* Go to [https://aws.amazon.com](https://aws.amazon.com)

## Step 2

* Log in to your account as a root user.

## Step 3

* Navigate to IAM under AWS services > Security, Identity & Compliance.

## Step 4

* Under IAM resources, navigate to User groups.

## Step 5

* Next, click Create group.

## Step 6

* Under Create user group, enter the group name Developers.

## Step 7

* In the search bar, type AdministratorAccess and press enter. Then, select the policy and click Create group.

## Step 8

* Create another group called QA and give it the AmazonEC2FullAccess policy.

# Task 2: Create AWS Account Users

## Step 1

* Navigate to Users under Access management. Then, click Add users.

## Step 2

* The first user’s name should be Emily. Select AWS Management Console access.
* Leave the default settings for the other options and click Next: Permissions.
* Note: You can add multiple users under the same policies.

## Step 3

* In the Add user to group area, select Developers and click Next: Tags

## Step 4

*  Do not add information under Add tags. Create the user, click Next: Review, and then click Create user in the next page.

## Step 5

* Click Download .csv to obtain the user’s login and URL credentials. Then, press close in the bottom right corner.

## Step 6

* Log in as an IAM user with Emily. Use the link/credentials provided in the .csv file and access the login page via the console login link in the .csv file (spreadsheet).
* AWS will force you to change the password upon your initial login.

## Step 7

* While logged in with the Emily user, create another user named Alex. Add Alex to the QA group and download the .csv file, following Steps 1–5 of Task 2 that you used for Emily.

## Step 8

* Log in as Alex and try to create a user with the details in the last .csv file you downloaded.
* Note that this cannot be done due to user restrictions.