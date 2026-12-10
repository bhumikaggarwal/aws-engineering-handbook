\# AWS IAM: Authentication, Authorization, Users, Policies, Groups and Roles



\## 1. Introduction to AWS IAM



Imagine you've started a company that provides a cloud-based document management application.



You've created an AWS account, launched an S3 bucket to store documents, configured a Lambda function to process uploaded files, and created a DynamoDB table to store file metadata.



Now imagine that your team grows:



\- A developer needs to upload and download files from S3.

\- Another developer needs to work with Lambda.

\- A database administrator needs access to DynamoDB.

\- Your application needs to communicate with S3 and DynamoDB.

\- An external development team needs temporary access to your AWS resources.



Would you give everyone the email address and password you used to create your AWS account?



Obviously not.



You need a way to identify each user, control what they can access, and define which operations they are allowed to perform.



This is precisely the problem AWS Identity and Access Management (IAM) solves.



\*\*IAM is an AWS service that helps you securely manage identities and control access to AWS resources.\*\*



Before understanding IAM, let's understand two fundamental security concepts.



\---



\## 2. Authentication vs Authorization



Imagine entering an office building.



At the entrance, the security guard checks your identity using your employee ID. Once your identity is verified, you enter the building.



But does entering the building mean you can access every room?



No. Your employee role determines which rooms you're allowed to enter.



This is the difference between authentication and authorization.



\### 2.1 Authentication: Who are you?



Authentication is the process of verifying an identity.



Examples:



\- Username and password.

\- Password and multi-factor authentication (MFA).

\- Temporary security credentials.

\- Federated sign-in through an external identity provider.



In AWS, authentication establishes which identity is making a request.



For example, when you sign in using your IAM user's credentials, AWS verifies that identity.



\### 2.2 Authorization: What are you allowed to do?



Authorization determines which actions an authenticated identity is permitted to perform.



For example:



\- Can this user create an S3 bucket?

\- Can this user upload files?

\- Can this user delete an EC2 instance?

\- Can this user access a particular DynamoDB table?



AWS uses policies and other access controls to evaluate these permissions.



> \*\*Remember:\*\* Authentication identifies the principal. Authorization determines what that principal can do.



In AWS, a principal can be an IAM user, an assumed role, the root user, or another supported identity.



\### Authentication vs Authorization – Quick Comparison



| Authentication | Authorization |

|---|---|

| Who are you? | What can you do? |

| Verifies identity | Evaluates permissions |

| Username, password, MFA | IAM policies and access controls |

| Establishes identity | Determines allowed actions |



\---



\## 3. Understanding the AWS Root User



When you create an AWS account, AWS automatically creates an identity called the root user.



It is associated with the email address and password used when creating the AWS account.



Think of the root user as the original owner of your AWS account.



It has full access to the account's AWS resources and certain account-level settings. Some tasks specifically require root user credentials.



For example:



\- Certain account-level changes.

\- Managing certain root-user security settings.

\- Specific billing and account-management operations.



The root user is not an ordinary IAM user. You cannot attach identity-based IAM policies to it to grant or restrict its permissions in the usual way.



\### Then why not use root for everything?



Because it has extremely powerful access.



If someone compromises your root credentials, they could potentially gain control over your entire AWS account.



AWS recommends:



\- Enable MFA for the root user.

\- Never share root credentials.

\- Avoid creating root access keys.

\- Do not use root for everyday development or administration.

\- Use a separate administrative identity for routine tasks.



Think of root as the master key that should be kept securely and used only when necessary.



\---



\## 4. What is an IAM User, and why do we need one?



An IAM user is an identity created inside your AWS account.



Unlike the root user, an IAM user can be assigned specific permissions according to its responsibilities.



For example, create an IAM user named `developer`.



You can allow this user to:



\- Upload and download files from a particular S3 bucket.

\- View selected Lambda functions.

\- Read application logs in CloudWatch.



But you don't have to allow the developer to:



\- Delete your AWS account.

\- Change billing information.

\- Create additional IAM users.

\- Access unrelated resources.



This is the \*\*principle of least privilege:\*\* give an identity only the permissions necessary to perform its responsibilities.



Each identity gets permissions appropriate to its job.



An important modern AWS best practice: IAM users are not always the preferred way to provide human access. AWS recommends IAM Identity Center for workforce access in many environments and temporary credentials through roles where possible. IAM users remain useful to understand, especially when learning traditional IAM and working with certain legacy or specific integration scenarios.



\### How many IAM users can one root user have?



An AWS account can have up to 5,000 IAM users by default.



These users all belong to the same AWS account. They are not separate AWS accounts, and they do not each have a separate root user.



\---



\## 5. What are IAM Policies?



Now that we understand identities, let's answer the next question.



How does AWS know what an IAM user is allowed to do?



Through IAM policies.



An IAM policy is a document that defines permissions.



It specifies:



\- Which actions are allowed or denied.

\- Which AWS resources those actions apply to.

\- Under which conditions the actions are permitted.



For example, suppose your developer needs to upload files to your S3 bucket.



You can create a policy that allows:



| Field | Value |

|---|---|

| Service | S3 |

| Action | PutObject |

| Resource | Your specific S3 bucket objects |

| Effect | Allow |



This means the user can upload objects to the specified bucket, but it doesn't automatically grant permission to delete objects or manage the bucket.



\### How does AWS evaluate a policy?



AWS follows a default-deny approach.



\- An action is denied by default unless an applicable permission allows it.

\- An explicit Deny overrides an Allow.

\- Other applicable controls, such as permissions boundaries and organization policies, can further restrict access.



\---



\## 6. Types of IAM Policies



\### A. AWS Managed Policies



These are policies created and maintained by AWS.



You don't have to write the permissions yourself.



Examples include:



\- `AmazonS3ReadOnlyAccess`

\- `AmazonS3FullAccess`

\- `AmazonEC2FullAccess`

\- `IAMReadOnlyAccess`



Suppose you are learning S3 and need broad S3 access for a temporary experiment.



You can attach an AWS managed S3 policy instead of manually writing every permission.



However, be careful: a policy such as AmazonS3FullAccess can provide much broader access than your application actually needs.



AWS controls the contents of these policies, and you cannot edit their permission definitions directly.



\### B. Customer Managed Policies



These are policies that you create and manage inside your AWS account.



Suppose your application uses a bucket named:



`python-s3-file-manager-20261203-a7k9`



You want your developer to upload and download objects from that bucket, but not manage other S3 buckets.



You can create a customer managed policy specifically for this requirement.



The advantages:



\- You control the permissions.

\- You can reuse the same policy across multiple users, groups, and roles.

\- You can update the policy centrally.

\- You can restrict access to specific resources.



This is generally preferable when you need reusable, carefully scoped permissions.



\### C. Inline Policies



An inline policy is embedded directly into one IAM user, group, or role.



It maintains a one-to-one relationship with that identity.



For example, if a particular role needs a unique permission that should not be reused elsewhere, an inline policy may be appropriate.



However, if you expect to reuse a policy, a managed policy is usually easier to maintain.



\### Policy Types – Quick Comparison



| Policy Type | Managed By | Reusable? |

|---|---|---|

| AWS Managed | AWS | Yes |

| Customer Managed | You | Yes |

| Inline | Embedded in an identity | No, directly associated with that identity |



\---



\## 7. How do we create a custom IAM policy?



IAM policies are generally written as JSON policy documents.



You can create them using:



\*\*1. Visual editor\*\*



Select services, actions, resources, and conditions through the AWS Console. AWS generates the policy document.



\*\*2. JSON editor\*\*



Write or paste the JSON policy directly.



The visual editor and JSON editor are two ways of creating the policy. The resulting IAM policy is still a JSON policy document.



\### General structure of a policy



Consider this example:



```json

{

&#x20; "Version": "2012-10-17",

&#x20; "Statement": \[

&#x20;   {

&#x20;     "Sid": "AllowFileUpload",

&#x20;     "Effect": "Allow",

&#x20;     "Action": \[

&#x20;       "s3:PutObject"

&#x20;     ],

&#x20;     "Resource": "arn:aws:s3:::my-document-bucket/\*"

&#x20;   }

&#x20; ]

}

```



Let's understand each field.



| Field | Meaning |

|---|---|

| Version | Policy language version |

| Statement | Contains one or more permission statements |

| Sid | Optional identifier for a statement |

| Effect | Allow or Deny |

| Action | AWS operation being allowed or denied |

| Resource | Resource to which the permission applies |

| Condition | Optional conditions under which the statement applies |



\### A practical S3 example



Suppose a developer needs to upload and download files from your project bucket.



You could create a customer managed policy like this:



```json

{

&#x20; "Version": "2012-10-17",

&#x20; "Statement": \[

&#x20;   {

&#x20;     "Sid": "UploadAndDownloadFiles",

&#x20;     "Effect": "Allow",

&#x20;     "Action": \[

&#x20;       "s3:PutObject",

&#x20;       "s3:GetObject"

&#x20;     ],

&#x20;     "Resource": "arn:aws:s3:::my-document-bucket/\*"

&#x20;   }

&#x20; ]

}

```



Notice something important:



\- `s3:PutObject` allows uploading objects.

\- `s3:GetObject` allows retrieving objects.

\- The Resource specifies which objects the permissions apply to.

\- It does not grant `s3:DeleteObject`, so the user cannot delete objects based on this policy alone.



Also, object permissions and bucket-level permissions are different. For example, listing objects requires `s3:ListBucket` on the bucket ARN, not the object ARN.



This is why understanding the difference between actions and resources matters when writing IAM policies.



\---



\## 8. What are IAM Groups?



Imagine your company has 20 developers.



Would you create the same S3, Lambda, and CloudWatch policies separately for every developer?



That would become difficult to manage.



IAM Groups solve this problem.



An IAM group is a collection of IAM users. You can attach policies to the group, and its users receive the permissions associated with those group policies.



\### Example



Suppose your company has:



\- Five developers.

\- Three database administrators.

\- Two security analysts.



You can create three groups and attach the appropriate policies to each group.



When a new developer joins, add them to the Developers group.



They automatically receive the permissions attached to that group.



When someone leaves the team, remove them from the group or deactivate their identity.



\### Why use groups?



\- Avoid attaching identical policies to every user.

\- Centralize permission management.

\- Make onboarding and offboarding easier.

\- Maintain consistent access for people with similar responsibilities.



An IAM group is for IAM users; you cannot nest groups or add IAM roles as group members.



\### IAM Group – General Flow



```text

&#x20;                 IAM GROUP

&#x20;                     |

&#x20;         +-----------+-----------+

&#x20;         |           |           |

&#x20;         v           v           v

&#x20;      User 1       User 2      User 3

&#x20;         |           |           |

&#x20;         +-----------+-----------+

&#x20;                     |

&#x20;                     v

&#x20;             Group Policies

&#x20;                     |

&#x20;                     v

&#x20;            Permissions Granted

```



\---



\## 9. Do we have to attach policies every time we need a new operation?



Let's say you're working on your file management project.



Initially, you only need to create an S3 bucket. Later, you want to upload a file. Then you want to download it. After that, you want to create a Lambda function.



Each operation requires different AWS API permissions.



Does this mean you must keep signing in as root and attaching a new policy every time?



No. You should plan permissions based on the responsibilities and expected operations of an identity or workload.



For example, instead of granting permissions one operation at a time, create a policy for the complete responsibility of your development environment.



Let's say you're working on your file management project.



Initially, you only need to create an S3 bucket. Later, you want to upload a file. Then you want to download it. After that, you want to create a Lambda function.



Each operation requires different AWS API permissions.



Does this mean you must keep signing in as root and attaching a new policy every time?



No. You should plan permissions based on the responsibilities and expected operations of an identity or workload.



You can also create a customer managed policy called `FileManager-Developer-Access` containing the required permissions for your project.



Attach it once to the developer group or role.



But how do you know which permissions you will need?



This is where planning and AWS tools help.



\### 1. Understand the workflow first



For example, if your project needs to:



\- Create an S3 bucket.

\- Upload objects.

\- Download objects.

\- List objects.

\- Delete objects.

\- Create and update Lambda functions.



You can identify the required API actions before starting.



\### 2. Use the AWS Service Authorization Reference



AWS publishes documentation for every service that explains its actions, resource types, and condition keys.



For example, the S3 authorization reference helps you distinguish `s3:PutObject`, `s3:GetObject`, `s3:ListBucket`, and other permissions.



\### 3. Use IAM Access Analyzer



IAM Access Analyzer can help generate policies based on activity recorded in CloudTrail. It can identify the actions an identity actually used during a period and help you refine permissions.



\### 4. Use IAM policy simulation



The IAM policy simulator helps you test whether a particular action would be allowed or denied by the policies you specify.



\### 5. Review last accessed information



IAM provides access information that helps administrators identify which services and actions have been used.



\### A better permission strategy



Start with the permissions needed for the planned workflow, then review actual usage and remove unnecessary access.



Don't simply attach AdministratorAccess because you might need more permissions in the future.



That would defeat the purpose of IAM.



\---



\## 10. IAM Roles



So far, we've discussed identities for people.



But what about applications and AWS services?



Imagine your file management application has a Lambda function that needs to upload processed files to S3.



Should you create an IAM user, generate access keys, and store those credentials inside your Lambda code?



No. That would introduce unnecessary long-term credentials and security risks.



This is where IAM Roles become important.



An IAM role is an identity that has a set of permissions but does not have its own long-term password or access keys.



Instead, an authorized user, application, or AWS service assumes the role and receives temporary security credentials.



Think of a role as a temporary access badge.



You receive the badge only if you are trusted to assume that role, and the badge grants the permissions associated with it.



\### Every role has two important parts



\*\*1. Trust policy: Who can assume this role?\*\*



It defines which principal is trusted to use the role.



For example, if you create a role for Lambda, the trust policy allows the Lambda service to assume it.



\*\*2. Permissions policy: What can the role do?\*\*



It defines which AWS actions the role can perform.



For example, the role may allow `s3:PutObject` on a specific S3 bucket.



> \*\*Remember:\*\*

>

> - Trust policy = Who can use the role?

> - Permissions policy = What can the role do?



\### Role – General Flow



```text

&#x20;      User / Application / AWS Service

&#x20;                    |

&#x20;                    v

&#x20;             Assume IAM Role

&#x20;                    |

&#x20;                    v

&#x20;              Trust Policy

&#x20;                    |

&#x20;             Identity Trusted?

&#x20;                    |

&#x20;                    v

&#x20;         Temporary Security Credentials

&#x20;                    |

&#x20;                    v

&#x20;            Permissions Policy

&#x20;                    |

&#x20;                    v

&#x20;            Access AWS Resources

```



\---



\## 11. Real-world use cases of IAM Roles



\### Use case 1: Lambda accessing S3



Let's return to your document management application.



A user uploads a document, API Gateway invokes Lambda, and Lambda needs to save information to S3.



Instead of embedding AWS access keys in your Python code:



1\. Create an IAM role for Lambda.

2\. Add a trust policy allowing the Lambda service to assume it.

3\. Attach a permissions policy allowing the required S3 operations.

4\. Assign that role as the Lambda function's execution role.



\#### Workflow



```text

&#x20;             API Gateway

&#x20;                  |

&#x20;                  v

&#x20;               Lambda

&#x20;                  |

&#x20;                  v

&#x20;            Assumes IAM Role

&#x20;                  |

&#x20;                  v

&#x20;      Receives Temporary Credentials

&#x20;                  |

&#x20;                  v

&#x20;               Amazon S3

&#x20;                  |

&#x20;                  v

&#x20;             Upload Object

```



Lambda automatically obtains temporary credentials through its execution role.



Your Python code can use Boto3 without embedding access keys:



```python

import boto3



s3 = boto3.client("s3")



s3.upload\_file(

&#x20;   "sample.txt",

&#x20;   "my-document-bucket",

&#x20;   "uploads/sample.txt"

)

```



Boto3 uses the credentials provided by the Lambda execution environment.



\### Use case 2: EC2 accessing DynamoDB



Imagine you deploy a Python application on an EC2 instance.



The application needs to read records from DynamoDB.



You create an IAM role with the required DynamoDB permissions and attach it to the EC2 instance through an instance profile.



The application obtains temporary credentials from the instance's role and accesses DynamoDB.



No hardcoded access keys are needed.



\#### Workflow



```text

&#x20;      EC2 Instance

&#x20;            |

&#x20;            v

&#x20;      Application

&#x20;            |

&#x20;            v

&#x20;      IAM Role

&#x20;            |

&#x20;            v

&#x20; Temporary Credentials

&#x20;            |

&#x20;            v

&#x20;       DynamoDB

```



\### Use case 3: Communication between two AWS accounts



Now imagine you have two AWS accounts:



\- Account A: Development environment.

\- Account B: Production environment.



Your development team needs controlled access to a particular resource in production.



You can create a role in Account B that trusts a principal from Account A.



The process looks like this:



```text

&#x20;             ACCOUNT A

&#x20;       Developer / IAM Identity

&#x20;                   |

&#x20;                   v

&#x20;         Requests AssumeRole

&#x20;                   |

&#x20;                   v

&#x20;             ACCOUNT B

&#x20;               IAM Role

&#x20;                   |

&#x20;                   v

&#x20;              Trust Policy

&#x20;         Trusts Account A Identity

&#x20;                   |

&#x20;                   v

&#x20;         Temporary Credentials

&#x20;                   |

&#x20;                   v

&#x20;          Access Allowed Resources

```



The role in Account B has its own permissions policy defining what the external account can do.



The trusted principal in Account A also needs permission to call `sts:AssumeRole` on that role.



This is called cross-account access.



It avoids sharing permanent access keys between accounts.



\### Use case 4: An external application accessing AWS



Suppose a company hosts an application outside AWS, perhaps on another cloud provider or its own infrastructure.



The application needs access to an S3 bucket.



Instead of storing permanent AWS access keys in that application, you can configure federation using an identity provider and an IAM role.



The external workload authenticates with the trusted identity provider and obtains temporary AWS credentials through a supported federation flow.



For workloads running on supported platforms, IAM Roles Anywhere can also provide temporary AWS credentials using X.509 certificates.



\#### General workflow



```text

&#x20;      External Application

&#x20;               |

&#x20;               v

&#x20;       Authenticate Identity

&#x20;               |

&#x20;               v

&#x20;     Trusted Identity Provider

&#x20;               |

&#x20;               v

&#x20;         Assume IAM Role

&#x20;               |

&#x20;               v

&#x20;     Temporary AWS Credentials

&#x20;               |

&#x20;               v

&#x20;            AWS Services

```



This is particularly useful for external workloads that need AWS access without managing permanent access keys.



A role is not just for communication between two AWS accounts.



It is also used for communication between AWS services, EC2 applications, Lambda functions, and external workloads.



\---



\## 12. Advanced Concepts



\### 12.1 Resource-based policies



Instead of attaching a policy to a user or role, you attach it to a resource.



For example, an S3 bucket policy can specify which principals may access that bucket.



\### 12.2 Permissions boundaries



Define the maximum permissions that identity-based policies can grant to a user or role.



They do not grant permissions by themselves.



\### 12.3 Service Control Policies (SCPs)



Used with AWS Organizations to set maximum available permissions for accounts or organizational units.



They do not grant permissions.



\### 12.4 IAM Identity Center



Helps centrally manage workforce access across multiple AWS accounts and applications.



\### 12.5 AWS Security Token Service (STS)



Provides temporary security credentials, including through role assumption.



\---



\## 13. The Central Idea of IAM



The central idea of IAM is simple:



> Every identity should have the right access, to the right resources, for the right purpose—and nothing more.



\---



\## 14. Complete IAM Concept Flow



```text

&#x20;                   AWS ACCOUNT

&#x20;                        |

&#x20;                        v

&#x20;                   ROOT USER

&#x20;                        |

&#x20;                        v

&#x20;                 IAM IDENTITIES

&#x20;                        |

&#x20;            +-----------+-----------+

&#x20;            |                       |

&#x20;            v                       v

&#x20;        IAM USERS               IAM ROLES

&#x20;            |                       |

&#x20;            v                       v

&#x20;       IAM GROUPS              TRUST POLICY

&#x20;            |                       |

&#x20;            v                       v

&#x20;     IDENTITY POLICIES       ASSUME ROLE

&#x20;            |                       |

&#x20;            |                       v

&#x20;            |              TEMPORARY CREDENTIALS

&#x20;            |                       |

&#x20;            +-----------+-----------+

&#x20;                        |

&#x20;                        v

&#x20;                AUTHENTICATION

&#x20;                        |

&#x20;                        v

&#x20;                 AUTHORIZATION

&#x20;                        |

&#x20;                        v

&#x20;                POLICY EVALUATION

&#x20;                        |

&#x20;                        v

&#x20;                 AWS RESOURCES

&#x20;                        |

&#x20;            +-----------+-----------+

&#x20;            |           |           |

&#x20;            v           v           v

&#x20;           S3         EC2         DynamoDB

```



\*\*Core concepts to remember:\*\*



| Concept | Main Purpose |

|---|---|

| Root User | Original owner of the AWS account |

| IAM User | Identity for an individual or workload |

| IAM Group | Organizes IAM users and their permissions |

| IAM Policy | Defines permissions |

| IAM Role | Provides temporary access through role assumption |

| Trust Policy | Defines who can assume a role |

| Permissions Policy | Defines what an identity can do |

| STS | Provides temporary security credentials |

| IAM Identity Center | Centrally manages workforce access |

| SCP | Sets permission guardrails across AWS accounts |

