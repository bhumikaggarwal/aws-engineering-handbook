##### **Amazon S3: Understanding Object Storage, Buckets, Storage Classes, Security and Hands-on Setup**



**why do we need Amazon S3?**

Imagine a user uploads a PDF invoice to your document management application.

Your application needs to store that file somewhere. You could store it on the disk of an EC2 instance, but that creates problems as your application grows:

\- What happens if the EC2 instance is replaced?

\- What if several application servers need access to the same file?

\- How will you store thousands or millions of uploaded documents?

\- How will you manage backups, durability, and storage costs?

This is where Amazon Simple Storage Service (Amazon S3) comes in.

Amazon S3 is an object storage service. It stores data as objects inside buckets. An object contains the actual data (such as a PDF, image, video, or backup) and associated metadata. A bucket is the container that holds those objects. 



**Object storage vs file storage vs block storage**

Object storage - Complete objects identified by keys - Documents, images, backups, logs, media

File storage - Files arranged in directories and folders - Shared file systems and application file shares

Block storage - Data split into fixed-size blocks - EC2 disks, databases, operating system volumes



S3 is object storage. It is excellent for storing and retrieving files, but it is not a replacement for a database or a normal mounted file system.



**How does S3 organize data?**





