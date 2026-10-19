Welcome to the AWS-Topics-from-kk-funda wiki!

DAY-5 : 
IAM examples create 3 groups
1) Devops Team - Admin access.
2) OPS Team   - s3,ec2 access. :: Policy Name: S3full access, EC2 full access 
3) DBA        - RDS Access. :: Policy Name: AmazonRDS Full Access

For Admin access policy name: Administrator access Type: AWS Managed-Job Function.

-> And custom Policy to create own Policy as per our requirement. 
-> IAM - Policies - Create Policy.

-> Based On custom policy you may allow access or deny or restrict access to the user Based on policy and attach this policy to users or groups.
-> Deny is the highest priority and need to allow on user level only.

eg:1 Krishna was in new employee with admin full access
 He has Group level full access on admin and S3 deny access policy for him.
 Now Krishna will him self give access for S3 to his account. 
ANS:- He can remove him self to avoid this type of things, its recommend to give least access to every user.


Day 10: EC2 
what is server:
Server is a small computer or hardware system design to process our request like store the data, resources, services, or applications to other devices over the internet.
server is called as instance in AWS.


 