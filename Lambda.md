
You might be wondering what other services does AWS offer for compute that are more convenient from a management perspective. This is where the term serverless comes in. AWS offers multiple serverless compute options. Serverless means that you cannot actually see or access the underlying infrastructure or instances that are hosting your application. The term “serverless” means that your code runs on servers, but you do not need to provision or manage these servers. Instead, all the management of the underlying environment from a provisioning, scaling, high availability, and maintenance perspective are taken care of for you. All you need to do is focus on your workflows and the rest is taken care of. 

AWS Lambda is one serverless compute option. Lambda's a service that allows you to upload your code into what's called a Lambda function. Configure a trigger and from there, the service waits for the trigger. When the trigger is detected, the code is automatically run in a managed environment, an environment you do not need to worry too much about because it is automatically scalable, highly available and all of the maintenance in the environment itself is done by AWS. If you have one or 1,000 incoming triggers, Lambda will scale your function to meet demand. Lambda is designed to run code under 15 minutes so this isn't for long running processes like deep learning. It's more suited for quick processing like triggering other services for automation or generating cost monitoring reports. 

While using AWS Lambda, you pay only for the compute time that you consume. Charges apply only when your code is running. 


## How does Lambda work
1. Upload Code to Lambda
2. Set code to trigger from an event source 
3. Code runs only when triggered
4. Pay for the compute time used






