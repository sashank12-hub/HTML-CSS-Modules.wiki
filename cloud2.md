Shared Responsibility
Shared Responsibility
Security and Compliance is a shared responsibility between AWS and the customer. This shared model can help relieve customer’s operational burden as AWS operates, manages and controls the components from the host operating system and virtualization layer down to the physical security of the facilities in which the service operates. The customer assumes responsibility and management of the guest operating system (including updates and security patches), other associated application software as well as the configuration of the AWS provided security group firewall. Customers should carefully consider the services they choose as their responsibilities vary depending on the services used, the integration of those services into their IT environment, and applicable laws and regulations. The nature of this shared responsibility also provides the flexibility and customer control that permits the deployment.

AWS responsibility “Security of the Cloud” - AWS is responsible for protecting the infrastructure that runs all of the services offered in the AWS Cloud. This infrastructure is composed of the hardware, software, networking, and facilities that run AWS Cloud services.

Customer responsibility “Security in the Cloud” – Customer responsibility will be determined by the AWS Cloud services that a customer selects. This determines the amount of configuration work the customer must perform as part of their security responsibilities. For example, a service such as Amazon Elastic Compute Cloud (Amazon EC2) is categorized as Infrastructure as a Service (IaaS) and, as such, requires the customer to perform all of the necessary security configuration and management tasks. Customers that deploy an Amazon EC2 instance are responsible for management of the guest operating system (including updates and security patches), any application software or utilities installed by the customer on the instances, and the configuration of the AWS-provided firewall (called a security group) on each instance. For abstracted services, such as Amazon S3 and Amazon DynamoDB, AWS operates the infrastructure layer, the operating system, and platforms, and customers access the endpoints to store and retrieve data. Customers are responsible for managing their data (including encryption options), classifying their assets, and using IAM tools to apply the appropriate permissions.

See this page on the AWS website for more details: https://aws.amazon.com/compliance/shared-responsibility-model/



Create Account
AWS Identity and Access Management (IAM) enables you to manage access to AWS services and resources securely. Using IAM, you can create and manage AWS users and groups, and use permissions to allow and deny their access to AWS resources. 

IAM is a feature of your AWS account offered at no additional charge. You will be charged only for use of other AWS services by your users.

To get started using IAM, or if you have already registered with AWS, go to the AWS Management Console and get started with these IAM Best Practices.



100%
1.
Question 1
Which solution below grants AWS Management Console access to an DevOps engineer?

1 / 1 point



Create IAM user for the engineer and associate relevant IAM managed policies to this IAM user  


Correct
2.
Question 2
Which of these IAM policies cannot be updated by you?

1 / 1 point

managed policy



Correct
3.
Question 3
Which of these services can establish a trusted relationship between your corporate Active Directory and AWS?

1 / 1 point



A​D Connector

Correct
4.
Question 4
What is the main difference between Cognito User Pool and Cognito Identity Pool?



Identity Pools provide temporary AWS credentials


5.
Question 5
How do you audit IAM user’s access to your AWS accounts and resources?

1 / 1 point

Using CloudTrail to look at the API call and timestamp



Correct


1.
Question 1
What security mechanism can add an extra layer of protection to your AWS account in addition to a username password combination?


M​ult-factor Authentication or MFA


​
2.
Question 2
If a user wanted to read from a DynamoDB table what policy would you attach to their user profile?

1 / 1 point



AmazonDynamoDBReadOnlyAccess


3.
Question 3
What are valid MFA or Multi-factor Authentication options available to use on AWS? Select all that apply.

1 / 1 point

Gemalto token

Correct




yubiKey

Correct

Google Authenticator

Correct


4.
Question 4
What format is an Identity and Access Management policy document in?

1 / 1 point


J​SON

Correct
5.
Question 5
Which are valid options for interacting with your AWS account? Select all that apply.

1 / 1 point

Command Line Interface

Correct

Software Development Kit

Correct

Application Programming Interface

Correct

AWS Console

Correct
