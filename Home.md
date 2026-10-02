Welcome to the AWS-Topics-from-kk-funda wiki!

DAY-5 : 
IAM examples create 3 groups
1) Devops Team - Admin access.
2) OPS Team   - s3,ec2 access. :: Policy Name: S3full access, EC2 full access 
3) DBA        - RDS Access. :: Policy Name: AmazonRDS Full Access

For Admin access policy name: Adminstaror access Type: AWS Managed-Job Function.

-> And custom Policy to create own Policy as per our requirement. 
-> IAM - Policies - Create Policy.

-> Based On custom policy you may allow access or deny or restrict access to the user Based on policy and attach this policy to users or groups.
-> Deny is the highest priority and need to allow on user level only.
 