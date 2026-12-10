##### **AWS Lambda: From Managing Servers to Building Event-Driven Applications**



Just Imagine you run an online food-delivery business.



Every day, customers place orders. Some days, you receive 20 orders. On weekends, you receive 2,000. Your application must process orders, calculate bills, update inventory, send confirmation emails, and notify delivery partners.



In a traditional setup, you might rent or maintain servers that stay ready to handle incoming requests. You need to think about server capacity, operating systems, patching, scaling, monitoring, and what happens when traffic suddenly increases.



But here's the interesting question:



What if you could focus only on processing the order, while someone else managed the infrastructure and provided compute capacity whenever required?



That's the idea behind serverless computing.



And one of AWS's most important services built around this idea is AWS Lambda.



AWS Lambda lets you run code without provisioning or managing servers. You provide the code, configure how it should run, and connect it to an event or invocation source. AWS manages the underlying compute infrastructure, execution environments, and scaling.



The name serverless can be misleading, though. Servers still exist. The difference is that you don't have to manage them directly.



###### **What exactly is AWS Lambda?**



AWS Lambda is a serverless compute service that executes code in response to events or direct invocations.



You can write functions in supported programming languages such as Python, Node.js, Java, and others. When Lambda receives an invocation, it runs your handler code in a managed execution environment.



Think of Lambda as a small worker that wakes up when a task arrives, performs that task, and returns or completes its work.



For example:



A customer uploads a document to Amazon S3.



An event is generated.



Lambda receives the event.



Your Python code validates the file.



It can extract information, store metadata, or notify another service.



You don't need to keep a dedicated server running just to wait for that upload.



###### **Server-based vs serverless: What's the real difference?**



Let's compare two ways of running the same order-processing application.



**A. Server-based architecture**



In a server-based architecture, you provision compute infrastructure such as Amazon EC2 instances.



Your application runs on those instances. You are responsible for choosing instance types, configuring the operating system, deploying the application, managing capacity, and maintaining the environment.

Even when there are no orders, your EC2 instances may still be running and incurring charges.



You can automate scaling with Auto Scaling, but you still manage the server-based architecture and its capacity configuration.



**B. Serverless architecture with Lambda**



Now imagine the same application using Lambda.

The application code runs when invoked. Lambda automatically manages the compute infrastructure and scales the number of execution environments based on incoming demand, subject to service quotas and configured concurrency limits.



**Does serverless mean Lambda is always cheaper?**



No. Lambda can be cost-effective for intermittent workloads because you aren't paying for an always-running EC2 instance. But for predictable, continuously busy workloads, provisioned compute can sometimes be more economical. You should compare actual workload patterns, resource requirements, and pricing.



**When should you choose which?**



**Choose EC2 when:**

* You need a continuously running application or background process.
* You need operating-system-level control.
* Your workload requires custom system software or a long-running process.
* You have predictable, sustained compute demand.



**Choose Lambda when:**

* You want to run code in response to events.
* Your workload is intermittent or unpredictable.
* You need short-lived processing tasks.
* You want to build APIs, automation, or loosely coupled services without managing servers.



**Think about it:** Would you run an EC2 instance just to resize an image whenever a user uploads a photo? Or would you prefer a function that runs only when an image arrives?



###### **How does Lambda actually work?**



A Lambda function has a few important building blocks:



**Function**: The AWS resource that contains your code and its configuration.

**Handler**: The entry point that Lambda calls when the function is invoked.

**Event**: The input data passed to your handler.

**Context**: Runtime information about the current invocation.

**Execution role**: The IAM role that determines which AWS resources the function can access.

**Runtime**: The language environment in which your code executes.



Consider this simple Python function:



def lambda\_handler(event, context):

&#x20;   name = event.get("name", "there")



&#x20;   return {

&#x20;       "statusCode": 200,

&#x20;       "body": f"Hello, {name}!"

&#x20;   }



Here:



lambda\_handler is the handler function.

event contains the input data.

context provides information about the invocation and execution environment.

The returned dictionary is the function's output.



For example, the event could be:



{

&#x20; "name": "Alex"

}



Lambda passes that event to your handler, and the function returns:



{

&#x20; "statusCode": 200,

&#x20; "body": "Hello, Alex!"

}



The shape of the event depends on the service or client invoking Lambda. An API Gateway event looks different from an S3 event or an SQS event.



###### **Lambda is event-driven: What does that mean?**



Let's understand this with a simple example.

Imagine a document management application. A user uploads a PDF to an S3 bucket.

Does your application need to continuously check the bucket to see whether a new file has arrived?

Not necessarily.

Instead, you can configure an S3 event notification. When a matching object is created, S3 sends an event that invokes your Lambda function.

This is event-driven architecture.

An event is a record that something has happened. A trigger connects an event source to a Lambda function so that the function can respond.

The event is commonly represented as JSON. Lambda passes the event data to the handler, where your code can inspect it and decide what to do.



**Two important ways Lambda receives events**

**1. Direct invocation (push model)**



An AWS service sends an event to Lambda when something happens.

Examples:

* S3 sends an event when an object is created.
* SNS invokes a subscribed Lambda function when a message is published.
* API Gateway invokes Lambda when an HTTP request reaches an endpoint.
* EventBridge can route matching events to Lambda.



**2. Event source mapping (polling model)**

For certain queues and streams, Lambda polls the source for records and invokes your function with batches of messages.

Examples:

* Amazon SQS
* Amazon Kinesis Data Streams
* Amazon DynamoDB Streams
* Amazon Managed Streaming for Apache Kafka
* This distinction matters: SQS does not normally push each message directly to Lambda. Lambda uses an event source mapping to poll the queue and process available messages.

###### 

###### **What can trigger a Lambda function?**



Lambda can work with many AWS services. Here are common examples grouped by the kind of event they generate.



| AWS Service | Example Event | What Lambda Can Do |

|---|---|---|

| Amazon S3 | A file is uploaded | Resize, validate, scan, or process the file |

| API Gateway | An HTTP request arrives | Run backend API logic |

| Amazon SNS | A message is published | Process notifications or fan out work |

| Amazon SQS | A message becomes available | Process queued background tasks |

| Amazon EventBridge | An event matches a rule | Automate a response to an event |

| EventBridge Scheduler | A scheduled time arrives | Run periodic jobs |

| DynamoDB Streams | A database item changes | Synchronize data or trigger workflows |

| Amazon Kinesis | Stream records arrive | Process streaming data |

| CloudWatch Logs | Matching log events arrive | Analyze or react to logs |

| Amazon Cognito | A user authentication event occurs | Customize authentication flows |

| AWS Step Functions | A workflow reaches a task | Execute one step in a larger process |



Other integrations include AWS IoT, CodePipeline, CloudFormation, SES, and more.

A useful way to remember the categories:

Storage events: S3

HTTP/API events: API Gateway and Lambda Function URLs

Messaging events: SNS and SQS

Database events: DynamoDB Streams

Time-based events: EventBridge Scheduler

Workflow events: Step Functions

Streaming events: Kinesis and Kafka integrations



A Lambda function can have multiple triggers. Each invocation receives the event data associated with that particular invocation.



###### **SNS vs SQS: How do they work with Lambda?**



This is one of the most useful integrations to understand because real applications often need to notify multiple systems or process tasks asynchronously.



**Amazon SNS: Publish and notify**



SNS is a publish-subscribe messaging service.

Imagine a customer places an order. Your application publishes an OrderPlaced message to an SNS topic.



That topic can have multiple subscribers:

* An email subscription sends an email.
* A Lambda subscription starts order-related processing.
* Another subscriber can notify an external system.

SNS is useful when one published message needs to reach multiple subscribers.

For Lambda integration, you subscribe the function to an SNS topic. When a message is published, SNS invokes the function asynchronously.



**Amazon SQS: Queue and process**



SQS is a message queue.

Imagine an e-commerce application receiving 5,000 orders in a short period. Instead of processing every order immediately in the customer-facing request, the application can place order-processing messages in an SQS queue.

Lambda polls the queue through an event source mapping, receives messages in batches, and processes them.



###### **Can Lambda run manually, or does it always need a trigger?**



This is a common misunderstanding.

A Lambda function can be invoked manually. It does not require an automatic trigger to be tested or executed.

You can invoke it through:

The AWS Lambda Console using a test event.

The AWS CLI using aws lambda invoke.

An AWS SDK such as Boto3.

A Lambda Function URL or another supported API integration.

The difference is between how a function is invoked and what automatically invokes it in a production application.

For example, while developing, you might manually send this test event:

{

&#x20; "name": "Developer"

}

Lambda invokes the handler with that JSON input. This lets you test the code without creating an S3 bucket event, SNS topic, or API Gateway integration.

In production, an event source or application usually invokes the function when the relevant event occurs.



###### **Creating a Lambda function: Console, CLI, and Boto3**



Let's create a simple Python Lambda function that returns a greeting.



**Method 1: AWS Management Console**

The console is the easiest way to understand the initial setup.

Sign in to the AWS Management Console.

Open the AWS Lambda service.

Choose Create function.

Select Author from scratch.

Enter a function name, such as hello-lambda.

Choose a Python runtime available in the console.

Select an architecture such as x86\_64.

Create or select an execution role.

Choose Create function.

Lambda creates the function and provides a basic execution role. The basic role generally allows the function to write logs to CloudWatch Logs.

Replace the sample code with:



def lambda\_handler(event, context):

&#x20;   return {

&#x20;       "message": "Hello from AWS Lambda!"

&#x20;   }



Choose Deploy, create a test event, and choose Test.

You have now created and invoked your first Lambda function.

Remember: the execution role is important. If your function needs to access S3, DynamoDB, SNS, or another AWS service, you must grant the relevant permissions to that role.



**Method 2: AWS CLI**

You can also create and manage Lambda functions from the command line.

Before creating a function, you need:

A deployment ZIP containing your code.

An IAM execution role ARN that Lambda can assume.

The required permissions for that role.

For a simple example, create a file named lambda\_function.py:

def lambda\_handler(event, context):

&#x20;   return {

&#x20;       "message": "Hello from AWS Lambda CLI!"

&#x20;   }

Package it:

zip function.zip lambda\_function.py

Then create the function:

aws lambda create-function \\

&#x20;   --function-name hello-lambda-cli \\

&#x20;   --runtime python3.14 \\

&#x20;   --role arn:aws:iam::ACCOUNT\_ID:role/LambdaExecutionRole \\

&#x20;   --handler lambda\_function.lambda\_handler \\

&#x20;   --zip-file fileb://function.zip \\

&#x20;   --region ap-south-1

Replace ACCOUNT\_ID and the role name with values from your AWS account. Use a runtime supported in your target AWS Region.

The CLI command creates the Lambda resource and uploads the deployment package. The IAM role must already exist and trust the Lambda service.



**Method 3: Python Boto3**



