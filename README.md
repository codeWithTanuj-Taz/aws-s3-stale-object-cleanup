# aws-s3-stale-object-cleanup
Automate deletion of stale Amazon S3 objects using AWS Lambda, Python, Boto3, and IAM with a 30-day retention policy.

# Automated Deletion of Stale Objects in Amazon S3

## Objective

The objective of this project is to automate the deletion of stale objects from an Amazon S3 bucket using AWS Lambda and Boto3.

The Lambda function identifies objects older than 30 days and deletes them automatically.

For testing purposes, the retention period was temporarily reduced to 2 minutes because newly uploaded S3 objects cannot easily be made 30 days old.

---

## AWS Services Used

- Amazon S3
- AWS Lambda
- AWS IAM
- Amazon CloudWatch
- Python 3.12
- Boto3

---

## Architecture

```text
                    ┌─────────────────────┐
                    │   Amazon S3 Bucket  │
                    │                     │
                    │ Uploaded Objects    │
                    └──────────┬──────────┘
                               │
                               │ List Objects
                               ▼
                    ┌─────────────────────┐
                    │     AWS Lambda      │
                    │    Python/Boto3     │
                    └──────────┬──────────┘
                               │
                     Check LastModified
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Object older than   │
                    │      30 days?       │
                    └──────────┬──────────┘
                               │
                              Yes
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Delete S3 Object  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  CloudWatch Logs    │
                    │  Deleted object IDs │
                    └─────────────────────┘
```

---

## 1. S3 Bucket Setup

An Amazon S3 bucket was created for testing:

```text
tanuj-automated-s3-cleanup
```

Several sample files were uploaded to the bucket.

For testing, the Lambda retention threshold was temporarily configured to 2 minutes.

### Screenshot(step by step instruction in shown in SS with marked arrows)
<img width="925" height="270" alt="Screenshot 2026-07-21 174856" src="https://github.com/user-attachments/assets/0afb4149-71e7-43f1-8b67-0ef8c08aa605" />

Give a name to the Bucket 
<img width="940" height="389" alt="Screenshot 2026-07-21 175118" src="https://github.com/user-attachments/assets/45c32fe1-8970-44f5-8f51-56c17d250679" />
Click create Bucket
<img width="946" height="561" alt="Screenshot 2026-07-21 175315" src="https://github.com/user-attachments/assets/3f158b64-ceec-445c-be35-485f903eee74" />
Select the bucket created and open it.
<img width="956" height="308" alt="Screenshot 2026-07-21 175553" src="https://github.com/user-attachments/assets/e9a7160b-608a-4634-96f2-9a109436b028" />
<img width="947" height="299" alt="Screenshot 2026-07-21 175618" src="https://github.com/user-attachments/assets/49dc8720-2ff2-4f71-bf8c-a37175b31428" />

Upload files in the bucket
<img width="959" height="444" alt="Screenshot 2026-07-21 180926" src="https://github.com/user-attachments/assets/ef6d698f-c9e1-4502-b582-f3bcec69ca15" />


---

## 2. Lambda IAM Role 

A dedicated IAM execution role was created:

```text
S3CleanupLambdaRole
```

The role uses Lambda as its trusted AWS service.

The AWS-managed policy:

```text
AWSLambdaBasicExecutionRole
```
was attached to allow the Lambda function to write execution logs to Amazon CloudWatch.

### Screenshot (step by step instruction in shown in SS with marked arrows)
Creat a IAM Role 
<img width="950" height="153" alt="Screenshot 2026-07-21 170539" src="https://github.com/user-attachments/assets/14eaf8d0-3cd6-4eaf-9980-9c138190bfda" />
Choose the used case
<img width="894" height="446" alt="Screenshot 2026-07-21 171011" src="https://github.com/user-attachments/assets/d6808c9a-34fd-4215-bfe6-7ae2421e9fbe" />
Add permission 
<img width="952" height="389" alt="Screenshot 2026-07-21 171446" src="https://github.com/user-attachments/assets/74a787d0-ab13-4df3-8e72-c4a6c1f42567" />
Enter the role Name and create Role
<img width="945" height="475" alt="Screenshot 2026-07-21 172237" src="https://github.com/user-attachments/assets/4ac48939-2148-4901-a130-61c98b6c1183" />
Click on permision Tab > Create inline policy 
<img width="782" height="353" alt="Screenshot 2026-07-21 172902" src="https://github.com/user-attachments/assets/685d53fa-eb34-4ebc-9a3b-369288aedc75" />
Click JSON tab Enter Inline policy 
<img width="570" height="247" alt="Screenshot 2026-07-21 181312" src="https://github.com/user-attachments/assets/2c13c26f-80ab-4518-b6f9-408389d4eda7" />
<img width="944" height="581" alt="Screenshot 2026-07-21 173554" src="https://github.com/user-attachments/assets/c8f1f604-6668-4020-97df-a9c362440725" />
Enter Policy Name and Create policy <img width="946" height="383" alt="Screenshot 2026-07-21 173952" src="https://github.com/user-attachments/assets/09cecb0c-54c3-4435-8227-a525c2a34867" /><img width="776" height="401" alt="Screenshot 2026-07-21 174154" src="https://github.com/user-attachments/assets/ef3cb061-4f46-4056-83f7-50e1663c6764" />


---

## 3. Least-Privilege S3 Permissions

An inline IAM policy was attached to the Lambda execution role.

The policy grants only the permissions required by the Lambda function:

- `s3:ListBucket`
- `s3:DeleteObject`

The permissions are scoped specifically to the project S3 bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::tanuj-automated-s3-cleanup"
    },
    {
      "Sid": "DeleteObjects",
      "Effect": "Allow",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::tanuj-automated-s3-cleanup/*"
    }
  ]
}
```

### Screenshot

<img width="570" height="247" alt="Screenshot 2026-07-21 181312" src="https://github.com/user-attachments/assets/5f35e27b-5aef-4f9c-8da2-7e83cefa9ef7" />


---

## 4. AWS Lambda Function

A Lambda function was created with the following configuration:

| Setting | Value |
|---|---|
| Function Name | `DeleteOldS3Object` |
| Runtime | Python 3.12 |
| Execution Role | `S3CleanupLambdaRole` |
| S3 Bucket | `tanuj-automated-s3-cleanup` |
| Production Retention | 30 Days |

### Screenshot (step by step instruction in shown in SS with marked arrows)
<img width="878" height="436" alt="Screenshot 2026-07-21 165608" src="https://github.com/user-attachments/assets/12848e1a-cd54-4223-ba3d-112b659ce342" />
Enter Name ans select the Runtime 
<img width="782" height="171" alt="Screenshot 2026-07-21 165218" src="https://github.com/user-attachments/assets/26d5d3b7-5656-4968-872e-000072ea6192" />
In Aditional setting Toggle on Custome execution role <img width="938" height="485" alt="Screenshot 2026-07-21 182222" src="https://github.com/user-attachments/assets/87597700-0209-431d-a6e6-e46f760135c7" />

Enter the Lambda code Set the Age Trheshold to 2 min for testing 
<img width="946" height="407" alt="Screenshot 2026-07-21 190602" src="https://github.com/user-attachments/assets/eff36655-3be5-476f-897e-de05dce4d31c" />

Create Test Event 
<img width="800" height="350" alt="Screenshot 2026-07-21 193725" src="https://github.com/user-attachments/assets/5283f545-acc2-4c25-b21f-891dcc4e7573" />
<img width="943" height="483" alt="Screenshot 2026-07-21 194141" src="https://github.com/user-attachments/assets/35243518-5404-45a0-994f-d0565e2e0b65" />


---

## 5. Lambda Function Code

The Lambda function uses Boto3 to communicate with Amazon S3.

A paginator is used with `list_objects_v2` so the function does not assume that all S3 objects will be returned in a single API response.

```python
import boto3
from datetime import datetime, timezone, timedelta

s3 = boto3.client("s3")

BUCKET_NAME = "tanuj-automated-s3-cleanup"

# Production retention period
AGE_THRESHOLD = timedelta(days=30)


def lambda_handler(event, context):

    current_time = datetime.now(timezone.utc)

    deleted_objects = []

    # Use paginator to support buckets containing many objects
    paginator = s3.get_paginator("list_objects_v2")

    for page in paginator.paginate(Bucket=BUCKET_NAME):

        if "Contents" not in page:
            continue

        for obj in page["Contents"]:

            last_modified = obj["LastModified"]

            # Compare timezone-aware LastModified with current UTC time
            if current_time - last_modified > AGE_THRESHOLD:

                s3.delete_object(
                    Bucket=BUCKET_NAME,
                    Key=obj["Key"]
                )

                deleted_objects.append(obj["Key"])

                print(f"Deleted: {obj['Key']}")

    return {
        "statusCode": 200,
        "message": "Cleanup completed successfully.",
        "deleted_objects": deleted_objects
    }
```


---

## 6. S3 Pagination

Amazon S3 `ListObjectsV2` can return a limited number of objects in a single response.

Instead of assuming that the bucket contains only one page of results, the Lambda function uses a Boto3 paginator:

```python
paginator = s3.get_paginator("list_objects_v2")

for page in paginator.paginate(Bucket=BUCKET_NAME):
```

This allows the Lambda function to process all pages of objects in the bucket.

---

## 7. Timezone-Aware Date Comparison

The current time is obtained in UTC using:

```python
current_time = datetime.now(timezone.utc)
```

Amazon S3 returns `LastModified` as a timezone-aware datetime value.

The function compares the object's modification time against the current UTC time:

```python
if current_time - last_modified > AGE_THRESHOLD:
```

This avoids mixing timezone-aware and timezone-naive datetime objects.

---

## 8. Testing

Because newly uploaded objects cannot easily be made 30 days old, the threshold was temporarily changed to 2 minutes:

```python
AGE_THRESHOLD = timedelta(minutes=2)
```

Several test files were uploaded to the S3 bucket.

After waiting for more than 2 minutes, the Lambda function was manually invoked using a test event:

```json
{}
```

### Screenshot

CLick on Test

<img width="943" height="483" alt="Screenshot 2026-07-21 194141" src="https://github.com/user-attachments/assets/0c992263-493b-4ee8-9cd0-7f40d2e0ccc1" />



The function identified objects older than the temporary threshold and deleted them.

The names of deleted objects were printed to the Lambda execution logs.

Example:

```text
Deleted: Upload-1.png
Deleted: Upload-3.png
Deleted: Upload-2.png
```

### Screenshot

<img width="937" height="576" alt="Screenshot 2026-07-21 194439" src="https://github.com/user-attachments/assets/cc2ff18d-8f71-47b2-8a7f-019fbeedb398" />


The S3 bucket was checked again to confirm that stale objects had been removed.

### Screenshot

<img width="947" height="446" alt="Screenshot 2026-07-21 194756" src="https://github.com/user-attachments/assets/0d237318-cc49-430f-b633-73436ac17b3d" />


---

## 9. Production Configuration

After testing was successfully completed, the retention threshold was changed back to 30 days:

```python
AGE_THRESHOLD = timedelta(days=30)
```

The Lambda function was deployed again with the production configuration.

Therefore, in the final version, an object is deleted only when it is more than 30 days old.

<img width="959" height="489" alt="Screenshot 2026-07-21 195532" src="https://github.com/user-attachments/assets/c934d256-37c8-476b-a387-88613ffea604" />


---

## S3 Lifecycle Rules vs AWS Lambda

Amazon S3 Lifecycle Rules provide native functionality for automatically expiring objects based on age. For a simple requirement such as deleting every object after 30 days, an S3 Lifecycle Rule is generally preferable because it requires no custom code or Lambda maintenance.

AWS Lambda is useful when deletion requires additional custom logic, such as filtering objects by naming patterns, prefixes, metadata, tags, or business rules. Lambda is also useful when the cleanup process needs to perform cross-service actions such as sending notifications or updating another AWS service.

---

## Key Learning Outcomes

This project demonstrates:

- Creating and configuring an Amazon S3 bucket
- Creating an AWS Lambda function using Python 3.12
- Using Boto3 to interact with Amazon S3
- Using Boto3 paginators
- Working with timezone-aware Python datetime objects
- Implementing least-privilege IAM permissions
- Deleting S3 objects programmatically
- Testing AWS Lambda manually
- Monitoring Lambda output using CloudWatch
- Understanding when S3 Lifecycle Rules should be preferred over Lambda

---

## Repository Structure

```text
S3-Stale-Object-Cleanup/
│
├── README.md
├── lambda_function.py
├── iam-policy.json
└── screenshots/
    ├── 01-s3-bucket.png
    ├── 02-s3-test-objects.png
    ├── 03-lambda-iam-role.png
    ├── 04-s3-inline-policy.png
    ├── 05-lambda-function.png
    ├── 06-lambda-code.png
    ├── 07-test-event.png
    ├── 08-test-result.png
    └── 09-s3-after-cleanup.png
```

---

## Conclusion

The project successfully demonstrates automated cleanup of stale Amazon S3 objects using AWS Lambda, Python, and Boto3.

The Lambda function uses pagination to process all objects, performs timezone-aware age calculations, and deletes objects exceeding the configured retention period.

The production retention period is configured to **30 days**, while a shorter **2-minute threshold** was used only during testing.
