# Logging AWS activity with CloudTrail

## Objective
This project shows how to turn on AWS CloudTrail and use it to record activity in an AWS account. I created a trail that stores its logs in an S3 bucket, then checked my EC2 instances and S3 buckets. I used the Event history page to see my own actions recorded with my user name, the service involved, and the time. Audit logs like these let a security team see who changed what in an account and when.

## Skills Learned
- Creating a CloudTrail trail and confirming that it is logging
- Understanding where CloudTrail stores log files in an S3 bucket
- Reading the Event history page to identify the user, service, and time of an action
- Filtering CloudTrail events by read-only status, event name, and resource
- Connecting audit logs to incident investigation and compliance needs
- Recognizing that logging is free for management events, while the S3 storage for logs can cost money

## Tools Used
- AWS Management Console
- AWS CloudTrail, including the Event history page and trails
- Amazon S3, used to store the CloudTrail log files
- Amazon EC2, used to check running instances

## Steps

### Part 1: Find CloudTrail
I opened the AWS console, searched for CloudTrail, and selected it. The CloudTrail home page opened in the US East (N. Virginia) Region and showed the Create a trail button.

![Ref 1: CloudTrail home page](images/ref1.png)
*Ref 1: CloudTrail home page in the US East (N. Virginia) Region, with the Create a trail button.*

### Part 2: Create a Trail
I selected Create a trail, which opened the Quick trail create page. I named the trail lab9-trail and kept the default log bucket, so CloudTrail created a new S3 bucket for the logs. The page noted that logging the events is free, but the S3 bucket that stores the logs can cost money. After I selected Create trail, the Trails list showed lab9-trail with the status Logging.

![Ref 2: Quick trail create page](images/ref2.png)
*Ref 2: Quick trail create page with the trail name lab9-trail and the S3 log bucket that CloudTrail created.*

![Ref 3: Trails list showing Logging](images/ref3.png)
*Ref 3: Trails list showing lab9-trail with the status Logging.*

### Part 3: Review EC2 and S3
I opened the EC2 dashboard, which showed 0 running instances in the US East (N. Virginia) Region. Then I opened the S3 bucket list. It showed the new aws-cloudtrail-logs bucket and an older bucket named it481-lab7-kms-sid. The older bucket held one JPG file. Inside the CloudTrail bucket, the AWSLogs folder held the log files.

![Ref 4: EC2 dashboard with 0 running instances](images/ref4.png)
*Ref 4: EC2 dashboard showing 0 running instances in the US East (N. Virginia) Region.*

![Ref 5: S3 bucket list](images/ref5.png)
*Ref 5: S3 bucket list with the aws-cloudtrail-logs bucket and the it481-lab7-kms-sid bucket.*

![Ref 6: Contents of the older bucket](images/ref6.png)
*Ref 6: Contents of the it481-lab7-kms-sid bucket, showing one JPG file.*

![Ref 7: Contents of the CloudTrail log bucket](images/ref7.png)
*Ref 7: Contents of the CloudTrail log bucket, showing the AWSLogs folder.*

### Part 4: Check Event History
On the CloudTrail dashboard, the Event history showed the setup events, such as StartLogging and CreateTrail, from 4:30 PM on November 1, 2026. I then opened the full Event history and filtered it to events that change resources by setting Read-only to false. The results showed my user name, IT481-Sid, and the resources each event touched. Next I filtered by the event name DescribeInstances, which showed my EC2 check at 4:31 PM. Finally, I filtered by ListBuckets, which showed my S3 check at 5:08 PM.

![Ref 8: Dashboard with Event history](images/ref8.png)
*Ref 8: CloudTrail dashboard with Event history, showing setup events such as StartLogging and CreateTrail.*

![Ref 9: Event history filtered to changes](images/ref9.png)
*Ref 9: Event history filtered to events that change resources, showing the user name IT481-Sid and the resources each event touched.*

![Ref 10: Event history filtered by DescribeInstances](images/ref10.png)
*Ref 10: Event history filtered by DescribeInstances, showing my EC2 check at 4:31 PM.*

![Ref 11: Event history filtered by ListBuckets](images/ref11.png)
*Ref 11: Event history filtered by ListBuckets, showing my S3 bucket check at 5:08 PM.*
