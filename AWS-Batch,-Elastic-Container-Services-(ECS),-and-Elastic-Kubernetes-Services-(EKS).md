If you weren't quite ready for serverless yet or you need access to the underlying environment, but still want efficiency and portability, you should look at AWS container services like Amazon Elastic Container Service, otherwise known as ECS. Or Amazon Elastic Kubernetes Service, otherwise known as EKS. 

Both of these services are container orchestration tools. A container in this case is a Docker container. Docker is a widely used platform that uses operating system level virtualization to deliver software in containers. For the purposes of our common bioinformatics workflows, a container can be used as a package for your code where you bundle dependencies as well as any configurations that are needed to run a particular workflow. These containers run on top of EC2 instances and run in isolation from each other similar to how virtual machines work. But in this case, the host is an EC2 instance. When you use Docker containers on AWS, you need processes to start, stop, restart, and monitor containers running across not just one EC2 instance, but a number of them together which is called a cluster. 

The process of doing these tasks is called container orchestration and it turns out it's really hard to do on your own. That's why orchestration tools such as **AWS Batch** were created to help you manage your containers. AWS Batch is a management/abstraction layer on top of ECS or EKS (and some other AWS resources). It does some things for you, like cost optimization, that can be difficult to do yourself. 

ECS is designed to help you run your containerized applications at scale without the hassle of managing your own container orchestration software. EKS does a similar thing, but uses different tooling and with different features. Both Amazon ECS and Amazon EKS can run on top of EC2. But if you don't want to even think about using EC2s to host your containers because you either don't need access to the underlying OS or you don't want to manage those EC2 instances, you can use a compute platform called AWS Fargate. Fargate is a serverless compute platform for ECS or EKS.

## ECS vs. EKS

# Components of AWS Batch
## Jobs 
## Job Definitions
## Job Queues
## Compute Environments