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