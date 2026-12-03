# Risk-assessment
# EXPERIMENT 4
ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS
# Aim
To identify storage assets in AWS S3, identify possible vulnerabilities and threats, and assess their likelihood, impact, and risk level.

# Software / Cloud Services Required
AWS Account
Microsoft Azure Account
Web Browser
Internet Connection
# Cloud Services Used

<img width="341" height="87" alt="image" src="https://github.com/user-attachments/assets/345d7a35-5270-4ffe-b362-45e857996006" />

# PART A — AWS S3 STORAGE ASSESSMENT
# Step 1: Login to AWS
Open the AWS Management Console.
Sign in using your AWS account.
Search for S3.
Select Amazon S3.
# Step 2: Select the S3 Bucket
Click Buckets.
Select the S3 bucket created in the previous experiment.
Record:
Bucket name
AWS Region
Number/type of objects

<img width="1040" height="458" alt="image" src="https://github.com/user-attachments/assets/2d5e7e0c-6e64-49b0-98aa-b72a8fef9382" />

# Step 3: Check Block Public Access
Open the S3 bucket.
Select Permissions.
Locate Block public access (bucket settings).
Check Block all public access.
# Record
ON → Secure configuration
OFF → Potential public-access risk

<img width="717" height="313" alt="image" src="https://github.com/user-attachments/assets/0aad0c46-ec37-460d-9132-88acef199968" />

# Step 4: Check Bucket Versioning
Select the Properties tab.
Locate Bucket Versioning.
Record whether it is:
Enabled
Disabled
# Security Purpose
Versioning helps recover previous versions of objects after accidental deletion or modification.

<img width="712" height="307" alt="image" src="https://github.com/user-attachments/assets/4e0542c7-f5d7-4f28-a675-69d9fc457df3" />

# Step 5: Check Default Encryption
Stay in the Properties tab.
Locate Default encryption.
Record the encryption type.
# Possible Configurations
SSE-S3
SSE-KMS
DSSE-KMS
# Security Purpose
Encryption protects stored data from unauthorized disclosure.

<img width="712" height="317" alt="image" src="https://github.com/user-attachments/assets/a69c08f3-b1d6-4388-8513-57a35ab876a6" />

# Step 6: Check Bucket Policy
Select Permissions.
Locate Bucket policy.
Check whether a bucket policy exists.
# Record
Policy exists
No policy
Note: A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

<img width="716" height="310" alt="image" src="https://github.com/user-attachments/assets/679db1e3-36ce-4675-bf51-eac983e5eea9" />

# Step 7: Check Object Ownership and ACL
In Permissions, locate Object Ownership.
Record the current configuration.
A common secure configuration is:

# Bucket owner enforced

This means:

ACLs are disabled.
Objects are owned by the bucket owner.
Access is controlled using policies.

<img width="693" height="302" alt="image" src="https://github.com/user-attachments/assets/78ffb3e2-ba25-4965-bee0-8a6af9fff776" />

# Step 8: Check Server Access Logging
Go to Properties.
Locate Server access logging.
Record whether it is:
Enabled
Disabled
# Security Purpose
Logging helps investigate suspicious or unauthorized access to the bucket.

<img width="717" height="300" alt="image" src="https://github.com/user-attachments/assets/478d181a-285a-4be1-90cf-bf76f28c4aa5" />

# PART B — AWS RISK ASSESSMENT
After checking the S3 configuration, identify possible vulnerabilities and threats.

Risk Formula
# Risk Score = Likelihood × Impact

# Likelihood Scale

<img width="211" height="263" alt="image" src="https://github.com/user-attachments/assets/87d89d33-1d52-4b1d-a40c-a2d07e768403" />

# AWS Risk Assessment
Students must use their actual configuration while preparing the final table.

<img width="1046" height="405" alt="image" src="https://github.com/user-attachments/assets/096de639-9c6c-4d16-afae-7cbfc405e6a1" />

Risk scores were calculated using the Likelihood × Impact method, and appropriate security mitigation measures were recommended.

# Result
AWS S3 security configurations were analyzed and potential risks were identified.
Risk levels were assessed and suitable security measures were recommended. 
