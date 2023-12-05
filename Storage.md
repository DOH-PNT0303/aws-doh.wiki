When you use Amazon EC2 instance those instances need access to four things: CPU, memory, a network, and storage. EC2 instances give you access to all these components but in this section we'll focus on storage. Depending on the EC2 instance that you launch, the EC2 instance may come with local storage called instance store volumes. These volumes are physically attached to the host, your EC2 instances running on top of. And you can write to it just like a normal hard drive. The catch here is that since this volume is attached to the underlying physical host, if you stop or terminate your EC2 instance, all data written to the instance store volume will be deleted. The reason for this, is that if you start your instance from a stop state, it's likely that EC2 instance will start up on another host. A host where that volume does not exist. Remember EC2 instances are virtual machines, and therefore the underlying host can change between stopping and starting an instance. But let's say you don't to lose your database everytime you stop an instance. This is where a service called Amazon Elastic Block Storage (EBS) becomes useful. 

With EBS, you can create virtual hard drives, that are called EBS volumes, that you can attach to your EC2 instances. These are separate drives from the local instance store volumes, and they aren't tied directly to the host that your EC2 is running on. This means, that the data that you write to an EBS volume can persist between stops and starts of an EC2 instance. EBS volumes come in all different sizes and types. How this works, is you define the size, type and configurations of the volume you need. Provision the volume, and then attach it to your EC2 instance. From there, you can configure your application to write to the volume and you're good to go. If you stop and then start the EC2 instance, the data in the volume remains. 

Since the use case for EBS volumes is to have a hard drive that is persistent it's probably important that you back that data up. EBS allows you to take incremental backups of your data called snapshots. It's very important that you take regular snapshots of your EBS volumes. This way, if a drive ever becomes corrupted, you haven't lost your data. And you can restore that data from a snapshot.

# Amazon Block Storage 
[Amazon Elastic Block Store (Amazon EBS)](https://aws.amazon.com/ebs) is a service that provides block-level storage volumes that you can use with Amazon EC2 instances. If you stop or terminate an Amazon EC2 instance, all the data on the attached EBS volume remains available.

To create an EBS volume, you define the configuration (such as volume size and type) and provision it. After you create an EBS volume, it can attach to an Amazon EC2 instance.

Because EBS volumes are for data that needs to persist, it’s important to back up the data. You can take incremental backups of EBS volumes by creating Amazon EBS snapshots.

## gp2 vs. gp3

# EBS Snapshot 
An [EBS snapshot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html) is an incremental backup. This means that the first backup taken of a volume copies all the data. For subsequent backups, only the blocks of data that have changed since the most recent snapshot are saved. 

Incremental backups are different from full backups, in which all the data in a storage volume copies each time a backup occurs. The full backup includes data that has not changed since the most recent backup.

# Amazon Simple Storage Service (S3)
Data is stored as objects, but instead of storing them in a file directory, you store them in buckets. The maximum object size that you can upload is 5 terabytes. You can also version objects to protect them from accidental deletion. What this means is that you always retain the previous versions of an object, like a paper trail. You can even create multiple buckets and store them across different classes or tiers of data. You can then create permissions to limit who can see or even access objects. 

And you can even stage data between different tiers. These tiers offer mechanisms for different storage use cases, such as data that needs to be accessed frequently compared to, audit data that needs to be retained for several years. Let's go through the notable ones. 

The first storage class is called S3 Standard and comes with 11 nines of durability. That means an object stored in S3 Standard has a 99.999999999 percent – that's a lot of nines – probability that it will remain intact after a period of 1 year. That's pretty high. Furthermore, data is stored in such a way that AWS can sustain the concurrent loss of data in two separate storage facilities. This is because data is stored in at least three facilities. So multiple copies reside across locations. Another useful way to use Amazon S3 is static website hosting, where a static website is a collection of HTML files and each file is akin to a physical page of the actual site. You can do this by simply uploading all your HTML, static web assets, and so forth into a bucket and then checking a box to host it as a static website. You can then enter the bucket's URL and bam! Instant website. And we say static, but that doesn't mean you can't have animations and moving parts to your website. That’s a pretty awesome way to start up that coffee blog. 



The next storage class is called S3 Standard-Infrequent Access or S3 Standard-IA. It’s used for data that is accessed less frequently but requires rapid access when needed. This means it's a perfect place to store backups, disaster recovery files, or any object that requires long-term storage. 



Another storage class or tier lends itself to that example we had earlier about audit data. Say, we need to retain data for several years for auditing purposes. And we don't need it to be retrieved very rapidly. Well, then you can use S3 Glacier Flexible Retrieval to archive that data. To use S3 Glacier Flexible Retrieval, you can simply move data to it, or you can create vaults and then populate them with archives. And if you have compliance requirements around retaining data for, say, a certain period of time, you can employ an S3 Glacier vault lock policy and lock your vault. You can specify controls such as write once, read many, or WORM, in a vault lock policy and lock the policy from future edits. Once locked, the policy can no longer be changed. You also have three options for retrieval. These range from minutes to hours, and you have the option of uploading directly to S3 Glacier Flexible Retrieval or using S3 Lifecycle policies. 

Lifecycle policies are policies you can create that can move data automatically between tiers. For example, say we need to keep an object in S3 Standard for 90 days, and then we want to move it to S3 Standard-IA for the next 30 days. Then after 120 days total, we want to move it to S3 Glacier Flexible Retrieval. With Lifecycle policies, you create that configuration without changing your application code, and it will perform those moves for you automatically. 

There are also other storage classes like S3 One Zone-Infrequent Access, S3 Glacier Instant Retrieval, and S3 Glacier Deep Archive that you can use. 

## Choosing a region
There are four key factors to choose a Region: Compliance, proximity, feature availability, and pricing. 
Compliance with data governance and legal requirements. Does the data need to live within a certain boundary or region? Then choose that region. 
Proximity: where are the users of the data located? Closer regions will mean faster data speeds. 
Feature availability: not all regions support all services or features of AWS. 
Pricing: operating AWS is more expensive in certain regions due to regulations and regional tax structures. 

## Availability Zones 
An Availability Zone is a single data center or a group of data centers within a Region. Availability Zones are located tens of miles apart from each other. This is close enough to have low latency (the time between when content requested and received) between Availability Zones. However, if a disaster occurs in one part of the Region, they are distant enough to reduce the chance that multiple Availability Zones are affected.
 




## Creating snapshots 

## Attaching snapshots to EC2 instances

# AMIs 

## Creating AMIs 

## Attaching AMIs to EC2 instances 