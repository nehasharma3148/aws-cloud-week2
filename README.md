# AWS Cloud Engineering - Week 2

## Overview

Implemented ReadOnly access control for an Amazon S3 bucket using IAM Policies and AWS CLI.

---

## Services Used

* Amazon S3
* IAM (Identity and Access Management)
* AWS CLI

---

## Tasks Performed

* Created S3 bucket: `s3-readonly-bucket`
* Uploaded sample files to S3
* Created custom IAM ReadOnly policy
* Created IAM user: `readonly-user`
* Attached the policy to the IAM user
* Configured AWS CLI profile
* Tested access permissions using AWS CLI

---

## IAM Policy Permissions

* `s3:ListBucket`
* `s3:GetObject`

---

## AWS CLI Commands

### List Bucket Objects

```bash
aws s3 ls s3://s3-readonly-bucket --profile s3-reader
```

### Upload Test

```bash
aws s3 cp test.txt s3://s3-readonly-bucket/ --profile s3-reader
```

### Result

```text
AccessDenied
```

---

## My Understanding

* IAM Policies define what actions a user can perform in AWS.
* Least Privilege means providing only the required permissions.
* ReadOnly access allows viewing objects but prevents uploading or deleting files.
* AWS CLI helps verify and test IAM permissions through command-line commands.
* Explicit deny always overrides allow in AWS security.

---

## Outcome

Successfully implemented and validated S3 ReadOnly access using IAM Policies and AWS CLI.

---

## Author

Neha Sharma
