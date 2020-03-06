## Install/Upgrade CLI

https://docs.aws.amazon.com/cli/latest/userguide/install-linux.html

Install:
`sudo pip3 install awscli`

Upgrade:
`sudo pip install --upgrade awscli`

## Profile 

- https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html#cli-multiple-profiles

```shell
aws configure --profile account1
aws configure --profile account2
```

You can then switch between the accounts by passing the profile on the command:

```shell
aws dynamodb list-tables --profile account1
aws s3 ls --profile account2
``` 

If you name a profile to be **default** it will become default profile i.e. when no --profile param in the command.

## ECR Credentials 

https://github.com/awslabs/amazon-ecr-credential-helper#Configuration
https://www.youtube.com/watch?v=ed6Nxpe0a6E (good tutorial)

To install:

```shell 
sudo yum install amazon-ecr-credential-helper

# Debian 
sudo apt update
sudo apt install amazon-ecr-credential-helper
```
Place the docker-credential-ecr-login binary on your PATH and set the contents of your `~/.docker/config.json` file to be:

```json
"credHelpers": 
{
  "credHelpers": {
        "{ACCOUNT_ID}.dkr.ecr.{ECR_REGION}.amazonaws.com": "ecr-login"
  }
}

# Don't use this. It will try to use ear-login when pulling any docker 
# image from anywhere, i.e., you will see error message:
# error="docker-credential-ecr-login can only be used with Amazon Elastic Container Registry."

{
  "credsStore": "ecr-login"
}
```

This configures the Docker daemon to use the credential helper for all Amazon ECR registries instead of `~/.docker/config.json` which stores credentials in the clear.