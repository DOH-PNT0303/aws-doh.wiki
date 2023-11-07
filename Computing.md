Deciding on what computing resource you'll need will depend on what you plan on doing. AWS has three primary computing resources that we commonly use: EC2, Batch, and Lambda. 

EC2 instances are virtual server instances in the cloud. 

Amazon ECS, EKS, and FARGATE are container management service for running Docker on a managed cluster of EC2 instances. 

AWS Lambda is a serverless compute for stateless code execution in response to triggers. 

We would use EC2 when... 

We might use Amazon ECS/Batch when... intensive computational work load is required. For example running BEAST or phylogenetic trees of tens of thousands of organisms. 

Lambda is a serverless computing resource which means.... and it's useful for smaller scripts with a run-time of Xx.