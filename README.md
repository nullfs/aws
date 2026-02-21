# AWS CloudFormation Sandbox
This repository contains CloudFormation examples and documents a few interesting
quirks which might be worth keeping in mind when writing templates. The goal is
to explore CF templates' capabilities and AWS EC2 automation.

## Commands
These are some of the most frequently used commands which have to be run when
deploying and managing the infrastructure. Some of them are not strictly related
to CloudFormation but they are documented nevertheless. Make sure to change
parameters to fit your AWS account.

- Create or update a stack:
  ```
  $ aws cloudformation deploy --stack-name RegionStack --template-file template/region/main.yaml

  Waiting for changeset to be created..
  Waiting for stack create/update to complete
  Successfully created/updated stack - RegionStack
  ```
- Delete a stack _without_ waiting for the result:
  ```
  $ aws cloudformation delete-stack --stack-name RegionStack
  ```
- Connect to an instance using Session Manager:
  ```
  $ aws ssm start-session --target i-0e034d74e10aef66d

  Starting session with SessionId: john.doe@example.com-74iy4cohel4xdzoq4kt56gsqv4
  ```
- List EC2 instances in a `podman ps -a` kind of format:
  ```
  $ aws ec2 describe-instances --query 'Reservations[].Instances[].[InstanceId, State.Name, ImageId, InstanceType, NetworkInterfaces[0].PrivateIpAddress]' --output text | column -N 'INSTANCE ID,STATUS,IMAGE ID,TYPE,IP ADDRESS' -t

  INSTANCE ID          STATUS   IMAGE ID               TYPE      IP ADDRESS
  i-09fba0be980196302  running  ami-0c42fad2ea005202d  t3.micro  192.168.0.47
  ```
- Execute a Systems Manager Automation runbook and poll execution status:
  ```
  $ watch -n 5 aws ssm get-automation-execution --automation-execution-id $(aws ssm start-automation-execution --document-name EC2-CouchbaseBackup --document-version '$DEFAULT' | jq -r .AutomationExecutionId) --output yaml

  Every 5.0s: aws ssm get-automation-execution --automation-execution-id 0dfec954-32f9-4afc-9f51-5998be052748 --output yaml

  AutomationExecution:
    AutomationExecutionId: 5998c954-32f9-9f51-4afc-0dfebe052748
    AutomationExecutionStatus: InProgress
    DocumentName: EC2-CouchbaseBackup
    DocumentVersion: '1'
    ExecutedBy: arn:aws:iam::507643021431:user/jakub.stenka@outlook.com
    ExecutionStartTime: '2026-02-23T14:24:02.263000+00:00'
  ```

## Troubleshooting
- *CloudFormation takes forever to create an EC2 and the deployment fails after 15-20 minutes.
  Event history in CloudTrail displays "Value (...) for parameter iamInstanceProfile.name is
  invalid" in the `"errorMessage"` in one of the `RunInstances` events. What could be the
  cause?*

  It happens when you forget to set `AWS::IAM::InstanceProfile`'s `InstanceProfileName`.
  Without it, AWS generates the profile name automatically and the logical ID of the resource
  is only used as one of the components in the final string. It's better to just set this
  property to something static.

- *Creating `SessionManagerPreferences` in a clean region fails because the
  `SSM-SessionManagerRunShell` document already exists. Isn't it something managed by AWS that
  should be left alone?*

  It's probably because someone clickops'd Session Manager's preferences into existence. It
  should be safe to delete it and let CloudFormation create it again. This document is a bit
  special but it is not owned by AWS so no problems there.

- *What's up with the `{{resolve:ssm:/aws/service/...}}` notation?*

  It looks up a value in Systems Manager Parameter Store. The AMI IDs in particular may differ
  between regions so this is a portable way of translating human-readable image names such as
  `al2023-ami-kernel-default-x86_64` to region-specific identifiers required by the
  `AWS::EC2::Instance` resource.

- *AWS Toolkit (cfn-lint) displays a diagnostic saying "ARN in Resource [...] contains
  hardcoded Partition in ARN [...]". Is that a problem?*

  No, most of the world uses the `aws` partition so the ARN you wrote is most likely portable
  enough for all foreseeable use cases. You can add the following entry into your
  _settings.json_ to get rid of it:
  ```
  "aws.cloudformation.diagnostics.cfnLint.customization": {
    "ignoreChecks": [
        "I3042"
    ]
  }
  ```

- *The user data I specified does nothing. How can I check what went wrong?*

  Attach to the instance with `aws ssm start-session` and check `/var/log/cloud-init.log`. One
  thing to note is that Amazon Linux 2023 is usually not running the latest cloud-init which
  means there's a chance that the features you used may not be supported by the AMI.
  ```
  2026-02-24 15:24:01,420 - schema.py[WARNING]: Invalid cloud-config provided: Please run 'sudo cloud-init schema --system' to see the schema errors.
  [root@ip-192-168-0-176 ssm-user]# cloud-init schema --system
  Error:
  Cloud config schema errors: mounts.0.4: 0 is not of type 'string', mounts.0.5: 2 is not of type 'string'
  ```

- *Is it wise to hard-code block device paths such as `/dev/xvdb` into templates? The general
  recommendation is to use `UUID=` or mount volumes by `LABEL=`.*

  In this case it should be fine since Amazon [documents][1] a udev(7) rule
  which guarantees that there will be symbolic links pointing to `/dev/nvme*`
  devices under path names matching the user-defined device names set in AWS
  Console (or in the `Device` property of CloudFormation's `AWS::EC2::VolumeAttachment`):

  > For Nitro-based instances, the block device mappings that are specified in
  > the Amazon EC2 console when you are attaching an EBS volume or during
  > AttachVolume or RunInstances API calls are captured in the vendor-specific
  > data field of the NVMe controller identification. With Amazon Linux AMIs
  > later than version 2017.09.01, we provide a udev rule that reads this data
  > and creates a symbolic link to the block-device mapping.

- *How to manage Systems Manager Automation preferences using CloudFormation?*

  At the moment, this doesn't seem to be possible. You can use the following AWS CLI commands
  instead and provision a dedicated CloudWatch log group manually:
  ```
  aws ssm update-service-setting --setting-id /ssm/automation/customer-script-log-destination --setting-value CloudWatch
  aws ssm update-service-setting --setting-id /ssm/automation/customer-script-log-group-name --setting-value /aws/ssm/automation
  ```

- *I ran the commands above and set up logging but can't see any logs from my runbooks. Why?*

  Regardless of who is running the user-defined Automation document, it seems like it needs to
  have an attached IAM role with necessary CloudWatch permissions to actually log the output of
  `aws:executeScript` steps. This is in contrast to AWS-defined runbooks which don't work that
  way, at least according to the official [documentation][2]:

  > For runbooks that you own, the same permissions must be added to the IAM service role (or
  > AssumeRole) you use to run the runbook.

- *How to connect to a Jupyter Lab remotely?*

  You just need to run `AWS-StartPortForwardingSession` and install Jupyter on
  the remote machine. Port 8888 is the default.

  ```
  aws ssm start-session --target i-00917c49537ccf1a9 \
                        --document-name AWS-StartPortForwardingSession \
                        --parameters '{"portNumber":["8888"],"localPortNumber":["8888"]}'
  ```

  To automate startup with systemd:

  ```
  [Unit]
  Description=Jupyter Lab
  After=network.target

  [Service]
  Type=simple
  User=ec2-user
  WorkingDirectory=/var/lib/xvdb/jupyter
  Environment="PATH=/var/lib/xvdb/env/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
  Environment="HOME=/var/lib/xvdb/jupyter"
  ExecStart=/var/lib/xvdb/env/bin/jupyter lab --no-browser --ip=127.0.0.1 --port=8888 --ServerApp.token='' --ServerApp.password=''
  Restart=on-failure
  RestartSec=5

  [Install]
  WantedBy=multi-user.target
  ```

- *How to set up Docker on an EC2?*
  ```
  sudo dnf install -y docker
  systemctl enable docker.service
  systemctl start docker.service
  ```
- *How to set up GitHub Actions?*
  ```
  $ sudo dnf install -y lttng-ust openssl-libs krb5-libs zlib libicu
  $ sudo -u ec2-user -s
  $ car /var/lib/xvdb
  $ curl -LO https://github.com/actions/runner/releases/download/v2.336.0/actions-runner-linux-x64-2.336.0.tar.gz
  $ ./config.sh --url https://github.com/<org>/<repo> --token ...

  # Authentication

  √ Connected to GitHub

  # Runner Registration

  Enter the name of the runner group to add this runner to: [press Enter for Default]

  Enter the name of runner: [press Enter for ip-10-1-0-13] virtual-medium

  This runner will have the following labels: 'self-hosted', 'Linux', 'X64'
  Enter any additional labels (ex. label-1,label-2): [press Enter to skip]

  √ Runner successfully added

  # Runner settings

  Enter name of work folder: [press Enter for _work]

  √ Settings Saved.
  ```

[1]: https://docs.aws.amazon.com/ebs/latest/userguide/identify-nvme-ebs-device.html
[2]: https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-action-logging.html
