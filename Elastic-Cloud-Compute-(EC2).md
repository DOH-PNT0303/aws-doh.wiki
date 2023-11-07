# Amazon Elastic Compute Cloud (EC2) 
EC2 is an Amazon service used for gaining access to virtual servers or computers. AWS built data centers consisting of their own fleet of physical servers and made those physical servers available to you to use. You can use whatever portion of the compute capacity available through AWS by requesting EC2 instances. 

EC2 runs on top of physical host machines managed by AWS using virtualization technology. When you spin up an EC2 instance, you aren't necessarily taking an entire host to yourself. Instead, you are sharing the host with multiple other instances, otherwise known as virtual machines. And a hypervisor (aka virtual machine manager) running on the host machine is responsible for sharing the underlying physical resources between the virtual machines. This idea of sharing underlying hardware is called multitenancy. The hypervisor is responsible for coordinating this multitenancy and it is managed by AWS. The hypervisor is responsible for isolating the virtual machines from each other as they share resources from the host. This means EC2 instances are secure. Even though they may be sharing resources, one EC2 instance is not aware of any other EC2 instances also on that host. They are secure and separate from each other. 

When you provision an EC2 instance, you can choose the operating system based on either Windows or Linux. You can provision thousands of EC2 instances on demand. Additionally you can configure whatever software you want to run on the instance. EC2 instances are also resizeable by vertically scaling it to make it bigger or smaller. 

# Types of EC2 instances 
There are many types of EC2 instances that you can launch and use. Each instance type is grouped under an instance family that has been optimized for certain types of computational tasks. The different instance families in EC2 are general purpose, compute optimized, memory optimized, accelerated computing, and storage optimized. 

* **general purpose instances** - provide a good balance of compute, memory, and networking resources. 

* **compute optimized instances** - ideal for compute-intensive tasks requiring more vCPUs (i.e., high performance computing tasks) 

* **memory optimized instances** - good for memory-intensive tasks or workloads that process large datasets in memory (i.e., tasks requiring higher RAM such as graphics processing) 

* **accelerate computing instances** - instances that use hardware accelerators such as Graphics Processing Units (GPUs) or Tensor Processing Units (TPUs) to perform certain tasks more efficiently than you could using CPUs (i.e., machine learning and deep learning models, graphics processing) 

* **storage optimized instances** - good for workloads requiring read write access to large datasets on local storage 

# EC2 Pricing 
There are different types of billing options available. 

1. On-Demand

You pay for the duration that your instance runs. This could be per hour or per second. This type of pricing is useful for when you want to quickly spin up instances to test workloads and get a baseline idea of average usage/run time of your workloads. To see the On-Demand hourly rate for your region visit the [Amazon EC2 On-Demand Instance Pricing](https://aws.amazon.com/ec2/pricing/on-demand/) page. 

**Ideal for:** short-term irregular workloads (spiky up and down workloads) that cannot be interrupted. No upfront costs or minimum contracts apply. The instances run continuously until you stop them, and you pay for only the compute time you use.

2. Savings Plan 

This is a billing option where AWS offers low prices on EC2 usage in exchange for a commitment to a consistent amount of usage measured in dollars per hour for a one or three-year term. 

**Ideal for:** Committed flexible access to compute services such as Fargate in addition to EC2. 

3. Reserved Instances 

These are suited for steady-state workloads or ones with predictable usage and offer you up to a 75% discount versus On-Demand pricing. You qualify for a discount once you commit to a one or three-year term and can pay for them with three payment options: all upfront, where you pay for them in full when you commit; partial upfront, where you pay for a portion when you commit; and no upfront, where you don't pay anything at the beginning. 

**Ideal for:** Commited and stead-state usage. 

4. Spot Instances 

These allow you to request spare Amazon EC2 computing capacity for up to 90% off of the On-Demand price. The catch here is that AWS can reclaim the instance at any time they need it, giving you a two-minute warning to finish up work and save state. You can always resume later if needed. So when choosing Spot Instances, make sure your workloads can tolerate being interrupted. A good example of those are batch workloads. 

**Ideal for:** Fault-tolerant, flexible, stateless workloads. 

5. Dedicated Hosts 

These are physical hosts dedicated for your use for EC2. These are usually for meeting certain compliance requirements and nobody else will share tenancy of that host.

**Ideal for:** Workloads that need to meet certain compliance requirements where multi-tenancy is prohibited. 

### **How do you choose the right cost plan for you?**

One thing that is helpful is to use the [AWS Cost Explorer](https://github.com/DOH-PNT0303/aws-doh/wiki/Cost-monitoring#aws-cost-explorer), which you can use to visualize, understand, and manage your AWS costs and usage over time. If you're considering your options for Savings Plans, you can use AWS Cost Explorer to analyze your Amazon EC2 usage over the past 7, 30, or 60 days. AWS Cost Explorer also provides customized recommendations for Savings Plans. These recommendations estimate how much you could save on your monthly Amazon EC2 costs, based on previous Amazon EC2 usage and the hourly commitment amount in a 1-year or 3-year Savings Plan.

# Amazon EC2 Auto Scaling

Scalability involves beginning with only the resources you need and designing your architecture to automatically respond to changing demand by scaling out or in. As a result, you pay for only the resources you use. The AWS service that provides this functionality for Amazon EC2 instances is Amazon EC2 Auto Scaling. By using Amazon EC2 Auto Scaling, you can add new instances to a work process when necessary and terminate them when no longer needed. There are different types of scaling plans: 

* Manual scaling - This scaling helps in managing the task of building or terminating EC2 instances on its own.

* Scaling based on a schedule - Developers can predict future traffic and can schedule the time for executing AWS Auto Scaling.

* Scaling based on demand - This scaling lets developers define required scaling in response to workload demand.

* Maintaining the current instance-level - Developers configure an Auto Scaling group for managing running instances.

To learn how to set up an auto-scaling group please refer to this [tutorial](https://www.simplilearn.com/tutorials/aws-tutorial/aws-auto-scaling#:~:text=How%20Does%20AWS%20Auto%20Scaling%20work%3F%201%20Configure,load%20and%20maintain%20a%20steady%20count%20of%20instances.). 

# EC2 Security Groups 
These act as a virtual firewall with security group rules that control the inbound traffic and outbound traffic. 

# EC2 key pairs 
When you launch an ec2 instance you can specify an existing key pair. private key is for ssh into your linux instance. Private keys need to be stored in a private place on your computer. 

 
# How EC2 works 
![](https://github.com/DOH-PNT0303/aws-doh/blob/main/Images/EC2_Steps.png)
## 1. Launch 
First you need to launch an instance. You begin by selecting a template with basic configurations for your instance such as the operating system (i.e. Linux, Ubuntu, etc...). As you prepare to launch your instance you will be able to specify security settings, as well as add tags to your instance to track resource usage. 

[insert gif on launching instance here]

## 2. Connect
Now that your instance is launched you can connect to your instance... 

[insert gif on launching instance here] 

## 3. Use 

[insert gif on launching instance here]

