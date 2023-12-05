When you use Amazon EC2 instance those instances need access to four things: CPU, memory, a network, and storage. EC2 instances give you access to all these components but in this section we'll focus on storage. Depending on the EC2 instance that you launch, the EC2 instance may come with local storage called instance store volumes. These volumes are physically attached to the host, your EC2 instances running on top of. And you can write to it just like a normal hard drive. The catch here is that since this volume is attached to the underlying physical host, if you stop or terminate your EC2 instance, all data written to the instance store volume will be deleted. The reason for this, is that if you start your instance from a stop state, it's likely that EC2 instance will start up on another host. A host where that volume does not exist. Remember EC2 instances are virtual machines, and therefore the underlying host can change between stopping and starting an instance. But let's say you don't to lose your database everytime you stop an instance. This is where a service called Amazon Elastic Block Storage (EBS) becomes useful. 


With EBS, you can create virtual hard drives, that are called EBS volumes, that you can attach to your EC2 instances. These are separate drives from the local instance store volumes, and they aren't tied directly to the host that your EC2 is running on. This means, that the data that you write to an EBS volume can persist between stops and starts of an EC2 instance. EBS volumes come in all different sizes and types. How this works, is you define the size, type and configurations of the volume you need. Provision the volume, and then attach it to your EC2 instance. From there, you can configure your application to write to the volume and you're good to go. If you stop and then start the EC2 instance, the data in the volume remains. 

Since the use case for EBS volumes is to have a hard drive that is persistent it's probably important that you back that data up. EBS allows you to take incremental backups of your data called snapshots. It's very important that you take regular snapshots of your EBS volumes. This way, if a drive ever becomes corrupted, you haven't lost your data. And you can restore that data from a snapshot.


 
Choosing a region
There are four key factors to choose a Region: Compliance, proximity, feature availability, and pricing. 
Compliance with data governance and legal requirements. Does the data need to live within a certain boundary or region? Then choose that region. 
Proximity: where are the users of the data located? Closer regions will mean faster data speeds. 
Feature availability: not all regions support all services or features of AWS. 
Pricing: operating AWS is more expensive in certain regions due to regulations and regional tax structures. 

# Availability Zones 
An Availability Zone is a single data center or a group of data centers within a Region. Availability Zones are located tens of miles apart from each other. This is close enough to have low latency (the time between when content requested and received) between Availability Zones. However, if a disaster occurs in one part of the Region, they are distant enough to reduce the chance that multiple Availability Zones are affected.
 
# S3 

# EBS Volumes

## gp2 vs. gp3


# Snapshots 

## Creating snapshots 

## Attaching snapshots to EC2 instances

# AMIs 

## Creating AMIs 

## Attaching AMIs to EC2 instances 