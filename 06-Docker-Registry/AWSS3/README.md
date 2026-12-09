# Upload Docker Image to AWS S3 Bucket

How to export a Docker image into a TAR archive, upload it to an Amazon S3 bucket, download it again, and restore the Docker image.


## Architecture

```text
       Docker Image
            |
            v
      docker save
            |
            v
     nginx-image.tar
            |
            v
       AWS CLI
            |
            v
       Amazon S3
            |
            v
       AWS CLI
            |
            v
     Download TAR File
            |
            v
       docker load
            |
            v
    Restored Docker Image
```

## AWS Services Used

- Amazon S3 – Object storage
- AWS IAM – Access management
- AWS CLI – S3 file upload and download

## Technologies Used

- Docker
- AWS S3
- AWS CLI
- Linux / Windows Terminal
- Git and GitHub

## Prerequisites

 AWS CLI installed
 AWS CLI configured
 IAM permissions for the required S3 bucket

## Step 1: Configure AWS CLI

```bash
aws configure
```

Enter your AWS credentials and region.

```text
AWS Region: ap-south-1
Output Format: json
```

## Step 2: Pull Docker Image

Download Nginx image.

```bash
docker pull nginx:latest
```

Verify:

```bash
docker images
```

## Step 3: Create S3 Bucket

1. Open AWS Management Console.
2. Navigate to Amazon S3.
3. Click Create bucket.
4. Enter a globally unique bucket name.
5. Select region ap-south-1.
6. Keep Block Public Access enabled.
7. Enable default encryption.
8. Create bucket.

Example bucket name:

```text
docker-image-backup-your-unique-id
```

## Step 4: Export Docker Image

Convert Docker image into a TAR archive.

```bash
docker save -o nginx-image.tar nginx:latest
```


## Step 5: Upload Image to S3

```bash
aws s3 cp nginx-image.tar \
s3://docker-image-backup-your-unique-id/docker-images/nginx-image.tar
```

## Step 6: Download Image from S3

```bash
aws s3 cp \
s3://docker-image-backup-your-unique-id/docker-images/nginx-image.tar \
nginx-image.tar
```

## Step 7: Restore Docker Image

Load the downloaded archive.

```bash
docker load -i nginx-image.tar
```

Verify the image:

```bash
docker images
```

## Step 8: Run Docker Container

```bash
docker run -d \
--name nginx-container \
-p 8080:80 \
nginx:latest
```

Check running containers:

```bash
docker ps
```

Open in browser:

```text
http://localhost:8080
```

## Step 9: Verify S3 Bucket

Open the AWS S3 Console and check:

```text
Bucket
  |
  └── docker-images/
          |
          └── nginx-image.tar
```

## IAM Permissions

The IAM identity used for this project needs the following permissions for the selected bucket:

- s3:ListBucket
- s3:PutObject
- s3:GetObject

For encryption using a customer-managed KMS key, additional KMS permissions may be required.

Use least-privilege IAM policies. Do not use root account credentials.

## Troubleshooting

### 1. AWS CLI Not Configured

Error:

```text
Unable to locate credentials
```

Solution:

```bash
aws configure
```

Or use an appropriate IAM role.

### 2. Access Denied

Error:

```text
AccessDenied
```

Solution:

- Check IAM permissions.
- Check bucket policy.
- Check AWS account and bucket name.
- Check encryption key permissions if using SSE-KMS.

### 3. Docker Image Not Found

Solution:

```bash
docker images
docker pull nginx:latest
```

### 4. TAR File Not Found

Solution:

```bash
ls -lh nginx-image.tar
```

Make sure you run the upload command from the directory containing the archive.

## Cleanup

Stop the container:

```bash
docker stop nginx-container
```

Remove the container:

```bash
docker rm nginx-container
```

Remove the local image:

```bash
docker rmi nginx:latest
```

Remove the local TAR archive:

```bash
rm nginx-image.tar
```
