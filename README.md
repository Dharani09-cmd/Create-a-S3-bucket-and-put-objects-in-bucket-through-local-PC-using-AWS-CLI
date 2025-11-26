README – Upload Files to Amazon S3 Using AWS CLI
Prerequisites

AWS CLI installed and configured with credentials (Access Key, Secret Key, Region). 
AWS Documentation
+1

IAM user must have S3 permissions (e.g. s3:CreateBucket, s3:PutObject, s3:GetObject, s3:ListBucket). 
educative.io
+1

1. Create an S3 Bucket

You can use either “high-level” or “API-level” AWS CLI commands. 
AWS Documentation
+1

a) Using high-level s3 mb command
aws s3 mb s3://my-unique-bucket-name
# or with region (if not default):
aws s3 mb s3://my-unique-bucket-name --region ap-south-1

b) Using API-level s3api command

For regions other than us-east-1:

aws s3api create-bucket --bucket my-unique-bucket-name --region ap-south-1 --create-bucket-configuration LocationConstraint=ap-south-1


For us-east-1, you may omit the LocationConstraint. 
AWS Documentation
+1

2. Upload Files / Objects
Upload a single file
aws s3 cp "/path/to/local/file.txt" s3://my-unique-bucket-name/

Upload a directory / multiple files recursively
aws s3 cp "/path/to/local/folder" s3://my-unique-bucket-name/ --recursive


You can also use aws s3api put-object for uploading via API-level method when needed. 
educative.io
+1

3. List Buckets / Objects

List all your buckets:

aws s3 ls


List objects inside a bucket:

aws s3 ls s3://my-unique-bucket-name/


AWS Documentation
+1

4. Download Objects
aws s3 cp s3://my-unique-bucket-name/file.txt /local/path/


AWS Documentation
+1

5. Optional: Delete Objects / Bucket

Delete a single object:

aws s3 rm s3://my-unique-bucket-name/file.txt


Delete all objects recursively (then delete bucket):

aws s3 rm s3://my-unique-bucket-name --recursive
aws s3 rb s3://my-unique-bucket-name


AWS Documentation
+1

6. Notes & Recommendations

Use globally unique bucket names (lowercase, digits, hyphens/dots, no upper-case) to avoid name collision. 
educative.io
+1

For many operations, the high-level s3 commands are simpler; for advanced control (encryption, bucket policies, etc.), s3api commands provide more flexibility. 
AWS Documentation
+1

If uploading large files, aws s3 cp uses multipart upload automatically.
