## overview
this guide should help you connect to your database using SSM, but you'll use AWS Cli on your pc instead of using the web
in these instructions, it is assumed that you are connecting to an instance already provisioned to you by Voclabs.
the deep-dive guide to using SSM can be found [here](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.htmlhttps://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html), but this should be enough to get you started

### requirements:

1. [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions)
2. [ssm plugin for aws cli](https://s3.amazonaws.com/session-manager-downloads/plugin/latest/windows/SessionManagerPluginSetup.exe)
3. your credentials - in your lab, click `AWS details` then click `show`. a subtle note is placed alongside the credentials to guide you on how to use them 

### lets go
* first, download the aws cli, then download the ssm plugin

* find your ec2 by running these commands-

windows cmd:

```batch
aws ec2 describe-instances --filters "Name=instance-state-name, Values=running" | find /i "instanceid"
```

linux:

```bash
aws ec2 describe-instances --filters "Name=instance-state-name, Values=running" | grep "instanceid"
```

* take note of the valueof `InstanceId`. it should look like `i-06f4z66c83z639cb0`

* connect to the ec2 by running this on windows or linux terminal (replace placeholder with your instance id):

```
aws ssm start-session --target "i-holloworldhello"
```

and thats it