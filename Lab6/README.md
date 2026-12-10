# Lab 06 – Cloud Resource Comparison Across AWS, Azure, and Google Cloud

**Course:** Cloud Migration (CST8913)  
**Student:** Justin AROGA

## 1. Cloud Resource Descriptions and Comparison Table

| # | Description | AWS (Service Name) | Azure (Service Name) | Google Cloud (Service Name) |
|---:|---|---|---|---|
| 1 | A compute service that provides scalable virtual machines for running applications. | Amazon EC2 | Azure Virtual Machines | Compute Engine |
| 2 | An object storage service used to store and retrieve data, commonly used for backups and static website content. | Amazon S3 | Azure Blob Storage | Cloud Storage |
| 3 | A managed relational database service that supports multiple database engines like MySQL, PostgreSQL, and SQL Server. | Amazon RDS | Azure SQL Database; Azure Database for MySQL and PostgreSQL (Flexible Server) | Cloud SQL |
| 4 | A serverless compute service that allows you to run code in response to events without provisioning or managing servers. | AWS Lambda | Azure Functions | Cloud Run functions (Cloud Functions) |
| 5 | A virtual private network service that allows you to create isolated networks within the cloud provider's infrastructure. | Amazon VPC | Azure Virtual Network (VNet) | Virtual Private Cloud (VPC) |
| 6 | A content delivery network (CDN) service that delivers data, videos, applications, and APIs to customers around the world with low latency. | Amazon CloudFront | Azure Front Door | Cloud CDN |
| 7 | A managed NoSQL database service designed for low-latency, high-scale applications. | Amazon DynamoDB | Azure Cosmos DB | Firestore |
| 8 | A block storage service for use with virtual machines, offering persistent storage for data. | Amazon EBS | Azure Managed Disks | Persistent Disk / Hyperdisk |
| 9 | A managed container orchestration service based on Kubernetes. | Amazon EKS | Azure Kubernetes Service (AKS) | Google Kubernetes Engine (GKE) |
| 10 | A service for managing user access and encryption keys to secure cloud resources. | AWS IAM / AWS KMS | Microsoft Entra ID / Azure RBAC / Azure Key Vault | Cloud IAM / Cloud KMS |
| 11 | A platform that automates application deployment and scaling without needing to manage infrastructure. | AWS Elastic Beanstalk | Azure App Service | App Engine |
| 12 | A service that provides monitoring and logging of applications and infrastructure, offering insights into resource usage and performance. | Amazon CloudWatch | Azure Monitor / Log Analytics | Cloud Monitoring / Cloud Logging |
| 13 | A domain name system (DNS) service that routes traffic globally and translates domain names to IP addresses. | Amazon Route 53 | Azure DNS / Azure Traffic Manager | Cloud DNS |
| 14 | A load balancing service that distributes incoming network traffic across multiple targets, improving application availability. | Elastic Load Balancing (ELB) | Azure Load Balancer / Application Gateway | Cloud Load Balancing |
| 15 | A service that automatically scales your cloud infrastructure based on demand, ensuring resources are available as needed. | Amazon EC2 Auto Scaling | Azure Virtual Machine Scale Sets with Azure Monitor autoscale | Managed instance groups (MIGs) with autoscaling |
| 16 | A message queuing service that enables applications to send and receive messages between different components. | Amazon SQS | Azure Service Bus | Pub/Sub (Cloud Tasks for task queues) |
| 17 | A managed real-time data streaming service that collects and processes large amounts of data from various sources. | Amazon Kinesis Data Streams | Azure Event Hubs | Pub/Sub |
| 18 | A fully managed, highly scalable data warehouse service optimized for analytics and large-scale queries. | Amazon Redshift | Azure Synapse Analytics (dedicated SQL pool) | BigQuery |
| 19 | A service that automates the execution of workflows and allows the integration of different cloud services in a sequence of steps. | AWS Step Functions | Azure Logic Apps | Workflows |
| 20 | A service that integrates multiple data sources and enables data migration, transformation, and movement across platforms. | AWS Glue | Azure Data Factory | Cloud Data Fusion |
| 21 | A data catalog and governance service that helps manage metadata across your data estate, supporting compliance and security. | AWS Glue Data Catalog / AWS Lake Formation | Microsoft Purview | Knowledge Catalog (formerly Dataplex Universal Catalog) |
| 22 | A set of machine learning and AI services that provide pre-built models, APIs, and tools for developers to easily implement AI in their apps. | Amazon Bedrock / Amazon SageMaker AI / AWS AI services | Microsoft Foundry (formerly Azure AI Foundry) / Foundry Tools / Azure Machine Learning | Vertex AI / Google Cloud AI APIs |
| 23 | A service that allows you to define and deploy infrastructure using code, automating the management of cloud resources. | AWS CloudFormation | Azure Resource Manager (ARM templates / Bicep) | Infrastructure Manager |
| 24 | A fully managed CI/CD service that automates the building, testing, and deployment of applications to production environments. | AWS CodePipeline / AWS CodeBuild / AWS CodeDeploy | Azure Pipelines | Cloud Build / Cloud Deploy |
| 25 | A desktop as a service (DaaS) offering that allows you to deploy virtual desktops in the cloud and access them remotely. | Amazon WorkSpaces | Azure Virtual Desktop | Partner VDI solutions on Google Cloud (e.g., Citrix DaaS) |
| 26 | A backup and disaster recovery service that helps to protect your data by creating backups and replicas of your cloud resources. | AWS Backup / AWS Elastic Disaster Recovery | Azure Backup / Azure Site Recovery | Backup and DR Service |
| 27 | A service designed for big data analytics, allowing organizations to store, process, and analyze large datasets in real time. | Amazon EMR | Azure Databricks | Dataproc |
| 28 | A file storage service for storing and sharing files with users, typically used in shared file systems across applications. | Amazon EFS / Amazon FSx | Azure Files | Filestore |
| 29 | A service that helps you transcode, process, and stream media content such as video and audio. | AWS Elemental MediaConvert / MediaLive | Partner media solutions (Azure Media Services retired) | Transcoder API / Live Stream API |
| 30 | A real-time communication service used for sending notifications, emails, and text messages to users and devices. | Amazon SNS / Amazon SES / AWS End User Messaging | Azure Communication Services / Azure Notification Hubs | Firebase Cloud Messaging (push); partner email and SMS services |

### Notes on the comparison

- **Rows 3 and 10:** Multiple Azure services are listed because database engines, identity, authorization and key management are handled by separate products.
- **Row 5:** The description refers to isolated virtual networks, not VPN tunnels.
- **Row 17:** These services handle streaming ingestion; stream processing can be performed using Amazon Managed Service for Apache Flink, Azure Stream Analytics or Dataflow.
- **Rows 25, 29 and 30:** No exact single-product equivalent exists across all three providers. Partner solutions and complementary services are identified explicitly. Firebase Cloud Messaging is for push notifications, not general email or SMS delivery.

## 2. Summary Report

### Introduction

AWS, Microsoft Azure and Google Cloud offer similar cloud resources, but their names, features and management options differ. Comparing these resources helps an organization select suitable services when planning a cloud migration.

### Key Similarities and Differences

All three providers offer virtual machines, object storage, managed databases, networking and monitoring. Amazon EC2, Azure Virtual Machines and Compute Engine allow companies to run virtual servers without buying physical hardware. Amazon S3, Azure Blob Storage and Cloud Storage store objects such as backups and website files. However, storage tiers, prices, availability and access policies can differ.

Amazon RDS and Cloud SQL support several relational database engines. Azure provides separate services for SQL Server-compatible databases, MySQL and PostgreSQL. For NoSQL applications, DynamoDB, Cosmos DB and Firestore provide scalable data storage, but their data models and query methods are not identical.

Amazon EKS, Azure Kubernetes Service and Google Kubernetes Engine are based on Kubernetes. Developers can reuse many container deployment concepts, although networking, permissions and integrations require provider-specific configuration. Similarly, Lambda, Azure Functions and Cloud Run functions execute code in response to events without requiring developers to manage the underlying servers.

### Unique Features and Capabilities

AWS offers a wide range of application integration services. Amazon SQS supports queues, while Kinesis Data Streams collects continuous event streams. Azure Service Bus supports messaging features such as topics and sessions, while Event Hubs handles high-volume event ingestion. Google Pub/Sub distributes messages asynchronously, and Cloud Tasks provides controlled task dispatch.

Azure integrates closely with Microsoft enterprise technologies, including Microsoft Entra ID. Azure Hybrid Benefit may also reduce costs for organizations with eligible existing licenses. Google BigQuery provides serverless data warehouse analytics, while Amazon Redshift offers provisioned and serverless options. Azure Synapse Analytics combines data warehousing with other analytics capabilities.

Some services require several products to cover the same functionality. Identity management and encryption keys are separate security functions. CI/CD also combines build, test and deployment tools. Azure Media Services retired in 2024, so partner solutions are needed for comparable media processing. Google Cloud uses partner virtual desktop solutions rather than an exact first-party equivalent to Amazon WorkSpaces. These differences are important when estimating migration complexity.

### Naming Conventions

AWS frequently uses abbreviations and distinctive product names, such as EC2, S3, Lambda and DynamoDB. Azure often uses descriptive names such as Virtual Machines, Blob Storage and Virtual Network, alongside names such as Cosmos DB and Purview. Google Cloud commonly uses names that describe the function, such as Compute Engine, Cloud Storage, Cloud SQL and Cloud DNS.

Product names can change. Cloud Functions is now known as Cloud Run functions, and Azure AI Foundry is now Microsoft Foundry. Understanding the purpose of a service is therefore more useful than relying only on its name.

### Conclusion

The three providers offer similar cloud capabilities, but their services are not interchangeable in every situation. Before choosing a provider, an organization should evaluate its technical requirements, budget, security, existing skills and integration needs. Comparing functionality rather than names helps make better migration decisions.

## 3. References

- [AWS Documentation](https://docs.aws.amazon.com/)
- [Microsoft Azure Documentation](https://learn.microsoft.com/en-us/azure/)
- [Google Cloud Documentation](https://docs.cloud.google.com/docs)
- [Google Cloud: Compare AWS and Azure services to Google Cloud](https://docs.cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison)
- [Microsoft: AWS to Azure services comparison](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/services)
- [AWS: Choosing an application integration service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/application-integration-on-aws-how-to-choose.html)
- [Google Cloud: Virtual desktops](https://cloud.google.com/solutions/virtual-desktops)
- [Microsoft: Foundry Tools](https://learn.microsoft.com/en-us/azure/applied-ai-services/what-are-applied-ai-services)
