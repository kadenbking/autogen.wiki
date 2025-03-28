# Dynamic CloudFlare DNS Record with AWS Lambda for AutoScaled ECS Service

In an effort to save cost, the deployed AWS ECS Service was modified to use application auto scaling and thus only be available between 9-5 on weekdays. To enable auto-scaling, the following steps were followed:

> ### Step 1: Register the ECS Service with Application Auto Scaling
> 1. **Identify the ECS Service**: Note the ARN of your ECS service (e.g., `arn:aws:ecs:region:account-id:service/cluster-name/service-name`).
> 2. **Register Scalable Target**:
>    - Use the AWS CLI or SDK to register the ECS service’s task count as a scalable target with Application Auto Scaling. The resource ID will be in the format `service/cluster-name/service-name`.
>   - Command:
>      ```bash
>      aws application-autoscaling register-scalable-target \
>        --service-namespace ecs \
>        --resource-id service/your-cluster-name/your-service-name \
>        --scalable-dimension ecs:service:DesiredCount \
>        --min-capacity 0 \
>        --max-capacity 1
>      ```
>    - This sets the task count to scale between 0 (stopped) and 1 (running). Adjust `max-capacity` if you need multiple tasks during business hours.
> ### Step 2: Create Scheduled Actions
> Use Application Auto Scaling’s scheduled actions to adjust the `DesiredCount` of the ECS service based on a cron schedule. You’ll need two actions:
> - **Start (Scale Up)**: Set `DesiredCount` to 1 (or more) at 9 AM Monday–Friday.
> - **Stop (Scale Down)**: Set `DesiredCount` to 0 at 5 PM Monday–Friday.
> 1. **Define the Schedule in Cron Format**:
>    - AWS uses cron expressions in UTC. Adjust the times based on your time zone. For example, if your business hours are 9 AM to 5 PM Eastern Time (UTC-5), convert to UTC (2 PM to 10 PM UTC).
>    - **Start**: `cron(0 14 ? * MON-FRI *)` (Every weekday at 14:00 UTC = 9 AM ET).
>    - **Stop**: `cron(0 23 ? * MON-FRI *)` (Every weekday at 22:00 UTC = 5 PM ET).
> 2. **Create Scheduled Actions via AWS CLI**:
>    - **Start Action**:
>      ```bash
>      aws application-autoscaling put-scheduled-action \
>        --service-namespace ecs \
>        --scalable-dimension ecs:service:DesiredCount \
>        --resource-id service/your-cluster-name/your-service-name \
>        --scheduled-action-name start-business-hours \
>        --schedule "cron(0 14 ? * MON-FRI *)" \
>        --timezone "UTC" \
>        --scalable-target-action MinCapacity=1,MaxCapacity=1
>      ```
>    - **Stop Action**:
>      ```bash
>      aws application-autoscaling put-scheduled-action \
>        --service-namespace ecs \
>        --scalable-dimension ecs:service:DesiredCount \
>        --resource-id service/your-cluster-name/your-service-name \
>        --scheduled-action-name stop-business-hours \
>        --schedule "cron(0 23 ? * MON-FRI *)" \
>        --timezone "UTC" \
>        --scalable-target-action MinCapacity=0,MaxCapacity=0
>      ```
> 3. **Verify**:
>    - Check the scheduled actions:
>      ```bash
>      aws application-autoscaling describe-scheduled-actions \
>        --service-namespace ecs \
>        --resource-id service/your-cluster-name/your-service-name
>      ```
> ### Step 3: Test the Configuration
> - Monitor the ECS service in the AWS Management Console or via CLI (`aws ecs describe-services`) to ensure tasks start at 9 AM and stop at 5 PM on weekdays. Outside these hours, the `DesiredCount` should be 0, effectively stopping the service.

A consequence of this, however, was the ECS service generating a new publicly accessible IP address each time. In order to continue to use the service, one would need to find this new IP address daily. To fix this, the following steps were taken.

## Step 1: Create CloudFlare Record

In the appropriate CloudFlare account where a DNS name was already setup, an `A` record was created to point to the ECS service's public IP. In this case: `autogen.<dns-name>.com` -> `<public-ip>`
**It's also important to disable the Cloudflare proxy by selecting "DNS Only" since the proxy doesn't work with custom ports.**

## Step 2: Find Required CloudFlare Credentials

Two important credentials are needed from CloudFlare to set up the AWS Lambda function:
- The Zone ID for the domain
- An API key with access to edit the domain's DNS settings

To create the API key:
- Go to **Cloudflare Dashboard** -> **My Profile** -> **API Tokens** -> **Create Token** -> **Use `Edit zone DNS` Template**
- Under **Zone Resources` select the specific zone for your domain name.
- Add Start and End dates under TTL for how long the API key should remain active.
- Save the API key for later use.

## Step 3: Create an AWS IAM Role for Lambda to Execute Under

- In AWS, navigate to **IAM** -> **Roles** -> **Create Role**
- Under **AWS Service** choose **Lambda**
- Select the following 2 policy names:
   - AmazonECS_FullAccess
   - AWSLambdaBasicExecutionRole
- Give the role a name (ex. `LambdaEcsAccessPolicy`) and click **save**.

## Step 4: Write the Lambda Function Code

Create a new directory (ex. `lambda-function`) and within it, create a new python file (ex. `lambda_function.py`). Add the following code to the python file:
```python
import json
import requests
import boto3
import os

# Cloudflare credentials (store in AWS Secrets Manager or Environment Variables)
CLOUDFLARE_API_TOKEN = os.environ["CLOUDFLARE_API_TOKEN"]
CLOUDFLARE_ZONE_ID = os.environ["CLOUDFLARE_ZONE_ID"]
SUBDOMAIN = os.environ["SUBDOMAIN"]
ECS_CLUSTER_NAME = os.environ["ECS_CLUSTER_NAME"]
ECS_SERVICE_NAME = os.environ["ECS_SERVICE_NAME"]
REGION = os.environ["REGION"]

ecs_client = boto3.client("ecs", region_name=REGION)

def get_ecs_public_ip():
    """Fetches the public IP of the running ECS task"""
    tasks = ecs_client.list_tasks(cluster=ECS_CLUSTER_NAME, serviceName=ECS_SERVICE_NAME, desiredStatus="RUNNING")
    
    if not tasks["taskArns"]:
        print("No running tasks found.")
        return None

    task_arn = tasks["taskArns"][0]
    task_details = ecs_client.describe_tasks(cluster=ECS_CLUSTER_NAME, tasks=[task_arn])

    for container in task_details["tasks"][0]["attachments"][0]["details"]:
        if container["name"] == "networkInterfaceId":
            eni_id = container["value"]

            ec2_client = boto3.client("ec2", region_name=REGION)
            network_interface = ec2_client.describe_network_interfaces(NetworkInterfaceIds=[eni_id])
            public_ip = network_interface["NetworkInterfaces"][0]["Association"]["PublicIp"]
            return public_ip

    return None

def update_cloudflare_dns(new_ip):
    """Updates Cloudflare DNS A record with the new ECS task IP"""
    url = f"https://api.cloudflare.com/client/v4/zones/{CLOUDFLARE_ZONE_ID}/dns_records"
    headers = {
        "Authorization": f"Bearer {CLOUDFLARE_API_TOKEN}",
        "Content-Type": "application/json"
    }

    # Fetch existing DNS records
    response = requests.get(url, headers=headers)
    records = response.json()["result"]

    # Find existing A record
    record_id = None
    for record in records:
        if record["name"] == SUBDOMAIN:
            record_id = record["id"]
            break

    # Update the record
    if record_id:
        update_url = f"{url}/{record_id}"
        data = {"type": "A", "name": SUBDOMAIN, "content": new_ip, "ttl": 300}
        response = requests.put(update_url, headers=headers, json=data)
        return response.json()

    return {"error": "DNS record not found"}

def lambda_handler(event, context):
    print("Fetching ECS public IP...")
    new_ip = get_ecs_public_ip()

    if new_ip:
        print(f"Updating Cloudflare DNS to {new_ip}")
        result = update_cloudflare_dns(new_ip)
    else:
        result = {"error": "No public IP found"}

    return {"statusCode": 200, "body": json.dumps(result)}
```

While still in the `lambda-function` directory, install the necessary packages with:
```bash
pip install requests -t .
```

Finally, compress the directory for upload to AWS Lambda:
```bash
zip -r lambda_function.zip .
```

## Step 5: Create the AWS Lambda Resource

Run the following using the `aws cli`:

```bash
aws lambda create-function \
     --function-name update-cloudflare-dns \
     --runtime python3.11 \
     --role <arn-from-iam-task-role-in-step-3> \
     --handler lambda_function.lambda_handler \
     --timeout 30 \
     --memory-size 128 \
     --zip-file fileb://<path-to-lambda-function.zip>
```

## Step 6: Configure Lambda Environment Variables

In **AWS Lambda Console**, go to **Configuration** -> **Environment Variables**, and add:
| Key                  | Value                             |
|----------------------|-----------------------------------|
| CLOUDFLARE_API_TOKEN | Your Cloudflare API Token         |
| CLOUDFLARE_ZONE_ID   | Your Cloudflare Zone ID           |
| SUBDOMAIN            | Your A record from CloudFlare     |
| ecs.yourdomain.com   | Your ECS Cluster Name             |
| ECS_SERVICE_NAME     | Your ECS Service Name             |
| REGION               | `us-east-2` (or other AWS region) |

## Step 7: Create AWS EventBridge Rule

To trigger ** AWS Lambda** when the ECS task starts:
- Go to AWS EventBridge → Rules.
- Click Create Rule.
- Name it ecs-task-started.
- Choose Event Pattern and paste this:

```json
{
  "source": ["aws.ecs"],
  "detail-type": ["ECS Task State Change"],
  "detail": {
    "clusterArn": ["arn:aws:ecs:us-east-2:<YOUR_ACCOUNT_ID>:cluster/<ECS_CLUSTER_NAME>"],
    "group": ["service:<ECS_SERVICE_NAME>"],
    "lastStatus": ["RUNNING"]
  }
}
```

- Set Target → Choose AWS Lambda → Select update-cloudflare-dns.
- Click Create.

## Step 8: Test Lambda Manually

When you trigger your Lambda function based on an ECS task starting (via EventBridge), the event passed to the Lambda will contain details about the task state change.

Here’s an example of what the EventBridge event JSON might look like when ECS task state changes:

```json
{
    "version": "0",
    "id": "abcd-1234-5678-91011",
    "detail-type": "ECS Task State Change",
    "source": "aws.ecs",
    "account": "123456789012",
    "time": "2025-03-28T12:00:00Z",
    "region": "us-east-2",
    "resources": [
        "arn:aws:ecs:us-east-2:123456789012:task/<ECS_CLUSTER_NAME>/<ECS_SERVICE_NAME>/abcd1234"
    ],
    "detail": {
        "clusterArn": "arn:aws:ecs:us-east-2:123456789012:cluster/<ECS_CLUSTER_NAME>",
        "taskArn": "arn:aws:ecs:us-east-2:123456789012:task/<ECS_CLUSTER_NAME>/<ECS_SERVICE_NAME>/abcd1234",
        "lastStatus": "RUNNING",
        "desiredStatus": "RUNNING",
        "group": "service:<ECS_SERVICE_NAME>",
        "startedAt": 1614624000000,
        "stoppedAt": 1614624600000,
        "launchType": "FARGATE",
        "platformVersion": "1.4.0",
        "taskDefinitionArn": "arn:aws:ecs:us-east-2:123456789012:task-definition/<ECS_SERVICE_NAME>:1",
        "containerInstanceArn": "arn:aws:ecs:us-east-2:123456789012:container-instance/abc123"
    }
}
```

To manually test this in the AWS Lambda console, you can simulate this EventBridge event by creating a custom test event in Lambda with the same structure. For example:

1. Go to your Lambda console.
2. Click on Test → Create new test event.
3. Name it something like ECS-Task-Started-Test.
4. Paste the JSON above (or similar data) into the event input box.
5. Click Save changes and then Test.

If that works successfully, you're ready to test it through **Event Bridge**!

## Final Step: Stop and restart your ECS service

On a successful deployment, run: 
```bash
nslookup <Your A record from CloudFlare>
```

It should display the new public IP!
