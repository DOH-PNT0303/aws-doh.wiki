# What is Cloud Computing?
Cloud computing is the on-demand delivery of IT resources using a pay-as-you-go pricing model. This means that cloud computing allows you to request resources (i.e., 100 virtual servers, 1000 TB of storage) whenever you need them. When you're done using them you can return them and stop paying immediately. 

# Trade-off Between Data Centers and Cloud Computing 

Upfront expenses such as data centers, high performance computing clusters, physical servers, etc... require an initial investment before using them. These can be more cost-effective if you know that you'll be executing constant computationally intensive processes, but require in-house management and updating. Variable expenses such as cloud computing allow you to pay for only what you use which can be useful in scenarios where there is variable need for computation or if you don't know whether investing heavily in data centers and servers will be cost-effective for your needs. 

![](https://github.com/DOH-PNT0303/aws-doh/blob/main/Images/Cloud_Computing_PROS_CONS.png)

# Ways to interact with AWS Services 
How do I actually interact with these AWS services? And the answer is APIs. In AWS, everything is an API call. An API is an application programming interface. And what that means is, there are pre determined ways for you to interact with AWS services. And you can invoke or call these APIs to provision, configure, and manage your AWS resources. You can make API calls using the AWS Management Console or AWS CLI. 


## Using the AWS Management Console

The AWS Console is the first page you'll see when you log in where you'll be able to find the various services (e.g., EC2, Cost Explorer, Lambda, S3) offered by Amazon simply by using the search box at the top of the page.  

![](https://github.com/DOH-PNT0303/aws-doh/blob/main/GIFs/AWS_Console_Search.gif)

The AWS Management Console is browser-based. Through the console, you can manage your AWS resources visually and in a way that is easy to digest. This is great for getting started and building your knowledge of the services. It's also useful for building out test environments or viewing AWS bills, viewing monitoring and working with other non technical resources. 

We won't go over the AWS Management Console in too much detail here as there already exist great guides detailing the different components of the AWS Management Console ([Getting Started Guide - AWS Management Console](https://aws.amazon.com/getting-started/hands-on/getting-started-with-aws-management-console/)). The important takeaway here is that you can quickly search for any of the services we discuss on this wiki through the AWS Management Console search bar. 

## Using AWS Command Line Interface (CLI) 
To save time when making API requests, you can use the AWS Command Line Interface (AWS CLI). AWS CLI enables you to control multiple AWS services directly from the command line within one tool. AWS CLI is available for users on Windows, macOS, and Linux. 

By using AWS CLI, you can automate the actions that your services and applications perform through scripts. For example, you can use commands to launch an Amazon EC2 instance, connect an Amazon EC2 instance to a specific Auto Scaling group, and more.

More information on how to set up and use AWS CLI can be found [here](https://github.com/DOH-PNT0303/aws-doh/wiki/Setting-Up-AWS-CLI-and-Managing-Profiles). 


# Pros and Cons of Cloud Computing
When working in genomic epidemiology, selecting the right computational environment is critical for ensuring efficient data analysis, secure handling of sensitive data, and cost-effective resource allocation. Below, we outline key considerations for using cloud computing versus local machines, focusing on their respective strengths, trade-offs, and how they apply to genomic epidemiology workflows.

## Advantages of Cloud Computing 
### 1. Flexible Storage Sizes 
* **Large Dataset Handling**: Genomic epidemiology often involves analyzing massive datasets, including whole genome sequences, metadata, and alignment files. The cloud provides virtually unlimited storage, making it easy to scale as data size increases.

* **Pay-As-You-Go**: Cloud platforms allow teams to pay only for the storage they use, offering cost efficiency for projects with fluctuating data needs.

* **Data Backup and Redundancy**: Cloud providers typically offer built-in data redundancy and disaster recovery options, minimizing the risk of data loss.

### 2. Scalable Compute Resources 
* **Dynamic Scaling**: Cloud computing offers the ability to scale compute power up or down based on the analysis requirements. For example, small analyses may require minimal CPU and RAM. Large phylogenetic analyses or Bayesian modeling can leverage high-performance computing (HPC) clusters or GPUs.

* **Speed**: Access to large compute clusters can significantly reduce the runtime of computationally intensive workflows, such as assembling large viral genomes or running simulations for outbreak modeling.

### 3. Flexibility in Software Management and Collaboration
* **Custom Environments**: Currently, our cloud-based environments support the user's ability to flexibly manage their own software and dependencies.

* **Collaboration Across Teams**: Cloud-based environments make it easier to share workflows and outputs with collaborators globally, avoiding the need to manually transfer files.

## Challenges of Cloud Computing

### 1. Cost Considerations
* **Variable Costs**: While cloud computing offers flexibility, costs can accumulate quickly, especially for high-compute tasks or large datasets.

* **Budget Planning**: Genomic teams must carefully monitor usage and optimize workflows to avoid unexpected expenses.

### 2. Security Vulnerabilities

* **Data Breaches**: Despite robust security measures, cloud environments are still vulnerable to breaches, especially if access controls are not properly configured.

* **Compliance Challenges**: Handling sensitive data (e.g., patient metadata) on the cloud requires strict adherence to regulations like HIPAA or GDPR, which can add complexity. Currently, our WA DOH environments are only secured for **Category 1 data**. 

* **Shared Responsibility**: Security in the cloud follows a shared responsibility model. While the cloud provider secures the infrastructure, users are responsible for securing their applications and data.


# Choosing Between Cloud and Local Machine
## 1. When to Use Cloud Computing 
* Large-scale analyses that require dynamic scaling of compute resources. 
* Projects with unpredictable or large storage needs. 
* Greater flexibility for software installation and environment customization. 
* Collaborations that require frequent data sharing of Category 1 public data only. 
* Testing compatibility of software and pipelines across other operating systems. 

## 2. When to Use Local Machines 
* Smaller analyses that can be efficiently completed on existing hardware. 
* Situations requiring handling of sensitive data (Category 2-4), enhanced security, or offline operation. 
* Cost-sensitive projects with minimal resource requirements. 

