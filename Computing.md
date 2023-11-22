Deciding on what computing resource you'll need will depend on what you plan on doing. AWS has three primary computing resources that we commonly use: EC2, Batch, and Lambda. 

EC2 instances are virtual server instances in the cloud. 

Amazon ECS, EKS, and FARGATE are container management service for running Docker on a managed cluster of EC2 instances. 

AWS Lambda is a serverless compute for stateless code execution in response to triggers. 

We would use EC2 when... 

We might use Amazon ECS/Batch when... intensive computational work load is required. For example running BEAST or phylogenetic trees of tens of thousands of organisms. 

Lambda is a serverless computing resource which means.... and it's useful for smaller scripts with a run-time of less than 15 minutes.


Basic summary: 
If you are trying to host traditional applications and want full access to the underlying operating system like Linux or Windows, you are going to want to use EC2. If you are looking to host short running functions, service-oriented or event driven applications and you don't want to manage the underlying environment at all, look into the serverless AWS Lambda. If you are looking to run Docker container-based workloads on AWS, you first need to choose your orchestration tool. Do you want to use Amazon ECS or Amazon EKS? After you choose your tool, you then need to chose your platform. Do you want to run your containers on EC2 instances that you manage or in a serverless environment like AWS Fargate that is managed for you? 