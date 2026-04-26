# AWS Account Inventory

**Account ID:** 205130820238
**IAM User:** atulrathore
**Default Region:** us-east-2
**Date:** 2026-04-25

## Identity

```sh
aws sts get-caller-identity
```

```
UserId:  AIDAS7QV75KHKP6DPZIGR
Account: 205130820238
Arn:     arn:aws:iam::205130820238:user/atulrathore
```

## S3 Buckets (global)

```sh
aws s3 ls
```

| Bucket | Created |
|---|---|
| atuls-buck | 2024-10-17 |
| ayush-wedding | 2024-10-15 |
| cloud-keys | 2024-10-15 |
| jaysbuck | 2024-10-18 |
| learnhindiwithtrisha | 2026-04-18 |
| snowflake-datastore | 2024-05-20 |
| twc-dataset | 2024-03-30 |
| www.myfirststaticwebsite-44.com | 2022-03-28 |

## Lambda Functions

```sh
aws lambda list-functions --region us-east-2 --query 'Functions[].{Name:FunctionName,Runtime:Runtime}' --output table
aws lambda list-functions --region us-east-1 --query 'Functions[].{Name:FunctionName,Runtime:Runtime}' --output table
```

| Region | Function | Runtime |
|---|---|---|
| us-east-2 | myTestLambdaFunction1 | python3.8 |
| us-east-1 | _(none)_ | |

## SNS Topics (us-east-1)

```sh
aws sns list-topics --region us-east-1 --query 'Topics[].TopicArn' --output text
```

- `AvgCPU-rds-pg-labs`
- `MyFirstTopic`
- `rdspg-labs-email`

## IAM Users

```sh
aws iam list-users --query 'Users[].UserName' --output text
```

- adminuser
- atulrathore
- ayushrathore
- jayrathore
- santoshrathore

## IAM Roles (non-service)

```sh
aws iam list-roles --query 'Roles[?!starts_with(RoleName, `AWSServiceRole`)].RoleName' --output text
```

- AmazonSageMaker-ExecutionRole-20220215T164871
- ar-kinesis-role
- AWSCloud9SSMAccessRole
- AWSGlueDataBrewServiceRole-Demo
- AWSGlueServiceRole-Lab1-Crawler
- AWSGlueServiceRole-water_data_access
- AWS_InspectorEvents_Invoke_Assessment_Template
- cdk-admin-ar
- dms-cloudwatch-logs-role
- dms-vpc-role
- eksClusterRole
- event-processor-role-2oiqwdm7
- F1-role-sn0i1k26
- kinesis-analytics-lab-log-analytics-us-east-1
- kinesis-ar-test-role
- rds-monitoring-role
- rds-s3-integration-role
- RDSStopStartRole
- snowflake_access_role

## Empty / Not Found

### EC2 instances (us-east-1, us-east-2, us-west-1, us-west-2, ap-south-1)

```sh
for region in us-east-1 us-east-2 us-west-1 us-west-2 ap-south-1; do
  count=$(aws ec2 describe-instances --region $region --query 'length(Reservations[].Instances[])' --output text)
  echo "$region: $count EC2 instances"
done
```

### EKS clusters (us-east-1, us-east-2)

```sh
aws eks list-clusters --region us-east-1 --output text
aws eks list-clusters --region us-east-2 --output text
```

### RDS instances (us-east-1, us-east-2)

```sh
aws rds describe-db-instances --region us-east-1 --query 'DBInstances[].{ID:DBInstanceIdentifier,Engine:Engine,Status:DBInstanceStatus}' --output table
aws rds describe-db-instances --region us-east-2 --query 'DBInstances[].{ID:DBInstanceIdentifier,Engine:Engine,Status:DBInstanceStatus}' --output table
```

### DynamoDB tables (us-east-1, us-east-2)

```sh
aws dynamodb list-tables --region us-east-1 --output text
aws dynamodb list-tables --region us-east-2 --output text
```

### CloudFormation stacks (us-east-1, us-east-2)

```sh
aws cloudformation list-stacks --region us-east-1 --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE --query 'StackSummaries[].StackName' --output text
aws cloudformation list-stacks --region us-east-2 --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE --query 'StackSummaries[].StackName' --output text
```

### ECS clusters (us-east-1)

```sh
aws ecs list-clusters --region us-east-1 --output text
```

### SQS queues (us-east-1)

```sh
aws sqs list-queues --region us-east-1 --output text
```

### CloudFront distributions (global)

```sh
aws cloudfront list-distributions --query 'DistributionList.Items[].{ID:Id,Domain:DomainName,Enabled:Enabled}' --output table
```

### Route53 hosted zones (global)

```sh
aws route53 list-hosted-zones --query 'HostedZones[].{Name:Name,ID:Id}' --output table
```

## Notes

- Several IAM roles suggest past use of: SageMaker, Glue, Kinesis, DMS, EKS, RDS, Snowflake integration, Cloud9, CDK.
- SNS topics in us-east-1 reference RDS Postgres labs (`AvgCPU-rds-pg-labs`, `rdspg-labs-email`) — likely leftover from a tutorial.
- Only regions explicitly checked are listed; other regions may contain resources.
