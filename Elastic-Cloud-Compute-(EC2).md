# Amazon Elastic Compute Cloud (EC2) 
EC2 is an Amazon service used for gaining access to virtual servers or computers. AWS built data centers consisting of their own fleet of physical servers and made those physical servers available to you to use. You can use whatever portion of the compute capacity available through AWS by requesting EC2 instances. 

EC2 runs on top of physical host machines managed by AWS using virtualization technology. When you spin up an EC2 instance, you aren't necessarily taking an entire host to yourself. Instead, you are sharing the host with multiple other instances, otherwise known as virtual machines. And a hypervisor (aka virtual machine manager) running on the host machine is responsible for sharing the underlying physical resources between the virtual machines. This idea of sharing underlying hardware is called multitenancy. The hypervisor is responsible for coordinating this multitenancy and it is managed by AWS. The hypervisor is responsible for isolating the virtual machines from each other as they share resources from the host. This means EC2 instances are secure. Even though they may be sharing resources, one EC2 instance is not aware of any other EC2 instances also on that host. They are secure and separate from each other. 

When you provision an EC2 instance, you can choose the operating system based on either Windows or Linux. You can provision thousands of EC2 instances on demand. Additionally you can configure whatever software you want to run on the instance. EC2 instances are also resizeable by vertically scaling it to make it bigger or smaller. 

# How EC2 works 
![](https://github.com/DOH-PNT0303/aws-doh/blob/main/Images/EC2_Steps.png)
## 1. Launch 
First you need to launch an instance. You begin by selecting a template with basic configurations for your instance such as the operating system (i.e. Linux, Ubuntu, etc...). As you prepare to launch your instance you will be able to specify security settings, as well as add tags to your instance to track resource usage. 

## 2. Connect
Now that your instance is launched you can connect to your instance. 

## 3. Use 
