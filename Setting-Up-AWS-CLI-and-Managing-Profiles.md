The AWS Command Line Interface (CLI) is a powerful tool that enables users to manage AWS services from the command line. Below is a guide on how to set up AWS CLI, understand the `~/.aws/credentials file`, and manage multiple profiles for different AWS accounts.

# 1. What is AWS CLI? 
The AWS CLI is a tool that allows you to interact with AWS services through commands in a terminal or command prompt. It is ideal for automation, scripting, or managing resources without using the AWS Management Console.

**Prerequisites**
* A valid AWS account. 
* Access keys (Access Key ID and Secret Access Key) from the AWS Management Console. 
* A supported operating system (Windows, MacOS, Linux) 

# 2. Installing AWS CLI 
Install AWS CLI based on your operating system. Instructions can be found [here](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

# 3. Setting Up AWS CLI (first time)
To configure the AWS CLI for your account, you need your AWS Access Key ID and Secret Access Key 

**Initial Configuration**

Run the following command to configure the AWS CLI: 
```
aws configure --profile <profile-name> 
```
You will be prompted to provide; 
* AWS Access Key ID 
* AWS Secret Access Key 
* Default region (e.g. us-west-2) 
* Default output format (e.g. json, text, or table) 

This creates two files in the `~/.aws/ directory` (Linux/MacOS) or `%USERPROFILE%\.aws\` directory (Windows):
* `credentials`: Stores your access keys. 
* `config`: Stores region and output format settings. 

# 4. What is the `~/.aws/credentials` File? 
The `~/.aws/credentials` file stores the access keys used by the AWS CLI to authenticate with AWS services. It contains profiles, where each profile represents a set of credentials for a specific AWS account.

* Example Structure of `~/.aws/credentials` File
```
[default]
aws_access_key_id = YOUR_ACCESS_KEY
aws_secret_access_key = YOUR_SECRET_KEY

[account1]
aws_access_key_id = ACCOUNT1_ACCESS_KEY
aws_secret_access_key = ACCOUNT1_SECRET_KEY

[account2]
aws_access_key_id = ACCOUNT2_ACCESS_KEY
aws_secret_access_key = ACCOUNT2_SECRET_KEY
```
* **[default]**: the default profile used if no other profile is specified. 
* **[profile name]**: Custoe profiles for different AWS accounts. 


# 5. Using and Modifying Profiles 
**Adding or Modifying Profiles** 
To add or modify profiles, you can: 
1. Run `aws configure --profile <profile-name>` and follow the prompts for your access key and secret access key 
2. Manually edit the `~/.aws/credential` file using `vim`, `nano`, etc... 
```
[profile-name]
aws_access_key_id = NEW_ACCESS_KEY
aws_secret_access_key = NEW_SECRET_KEY
```

**Switching Between Profiles**
1. Use the --profile flag with AWS CLI commands to specify a profile:
```
aws s3 ls --profile <profile-name> 
```
You can also use this --profile flag for commands involving S3: 
```
aws s3 cp s3://bucket1/file.txt s3://bucket2/file.txt --profile <profile-name> 
```

2. You can set a profile as default for the sessions temporarily if you don't want to use the --profile flag 
```
export AWS_PROFILE=account1   # Linux/macOS
set AWS_PROFILE=account1      # Windows
```

**Checking Available Profiles**: 
List the profiles configured in your AWS CLI: 
```
cat ~/.aws/credentials
```
or
```
aws configure list-profiles 
```
