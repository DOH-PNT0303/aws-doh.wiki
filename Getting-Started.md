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

