# Lab 12-1 Cloud Trail

### Log entry from Nein's s3 bucket
![image](https://github.com/user-attachments/assets/2c4d9d65-eb57-450e-9a70-479e84faa1c9)

### Cloud trail logs
![image](https://github.com/user-attachments/assets/68e4fa9b-a4e3-4104-a100-e9845b99c1df)

### s3 write log
![image](https://github.com/user-attachments/assets/202d2291-db7b-4c18-b481-b96a24298db3)

I went through the process to setup logging of s3 writes however, the maximum number of trails has been reached. Therefore, I will find someone's existing CloudTrail to show the s3 write logs.

![image](https://github.com/user-attachments/assets/68dbe545-3046-4fd8-90e2-05c31d7bc3a7)

# Lab 14-1

### AWS Config Rule
![image](https://github.com/user-attachments/assets/6cf7bfa9-c323-4959-9fd1-005753f86b1c)

### Lambda Security Group Code
```

import boto3
import botocore
import json


APPLICABLE_RESOURCES = ["AWS::EC2::SecurityGroup"]

REQUIRED_PERMISSIONS = [
{
    "IpProtocol" : "tcp",
    "FromPort" : 80,
    "ToPort" : 80,
    "UserIdGroupPairs" : [],
    "IpRanges" : [{"CidrIp" : "0.0.0.0/0"}],
    "PrefixListIds" : [],
    "Ipv6Ranges": [
        {
            "CidrIpv6": "::/0"
        }
    ]
},
{
    "IpProtocol" : "tcp",
    "FromPort" : 443,
    "ToPort" : 443,
    "UserIdGroupPairs" : [],
    "IpRanges" : [{"CidrIp" : "0.0.0.0/0"}],
    "PrefixListIds" : [],
    "Ipv6Ranges": [
        {
            "CidrIpv6": "::/0"
        }
    ]
}]

def normalize_parameters(rule_parameters):
    for key, value in rule_parameters.items():
        normalized_parameters = {}
        normalized_key=key.lower()
        normalized_value=value

        if normalized_value == "true":
            normalized_parameters[normalized_key] = True
        elif normalized_value == "false":
            normalized_parameters[normalized_key] = False
        else:
            normalized_parameters[normalized_key] = True

    return normalized_parameters

def evaluate_compliance(configuration_item, debug_enabled):
    if configuration_item["resourceType"] not in APPLICABLE_RESOURCES:
        return {
            "compliance_type" : "NOT_APPLICABLE",
            "annotation" : "The rule doesn't apply to resources of type " +
            configuration_item["resourceType"] + "."
        }

    if configuration_item["configurationItemStatus"] == "ResourceDeleted":
        return {
            "compliance_type": "NOT_APPLICABLE",
            "annotation": "The configurationItem was deleted and therefore cannot be validated."
        }

    group_id = configuration_item["configuration"]["groupId"]
    client = boto3.client("ec2");

    try:
        response = client.describe_security_groups(GroupIds=[group_id])
    except botocore.exceptions.ClientError as e:
        return {
            "compliance_type" : "NON_COMPLIANT",
            "annotation" : "describe_security_groups failure on group " + group_id
        }

    if debug_enabled:
        print(("security group definition: ", json.dumps(response, indent=2)))

    ip_permissions = response["SecurityGroups"][0]["IpPermissions"]
    authorize_permissions = [item for item in REQUIRED_PERMISSIONS]
    revoke_permissions = [item for item in ip_permissions]

    if authorize_permissions or revoke_permissions:
        annotation_message = "Permissions were modified."
    else:
        annotation_message = "Permissions are correct."

    if revoke_permissions:
        if debug_enabled:
            print(("revoking for ", group_id, ", ip_permissions ", json.dumps(revoke_permissions, indent=2)))

        try:
            client.revoke_security_group_ingress(GroupId=group_id, IpPermissions=revoke_permissions)
            annotation_message += " " + str(len(revoke_permissions)) +" new revocation(s)."
        except botocore.exceptions.ClientError as e:
            return {
                "compliance_type" : "NON_COMPLIANT",
                "annotation" : "revoke_security_group_ingress failure on group " + group_id
            }

    if authorize_permissions:
        if debug_enabled:
            print(("authorizing for ", group_id, ", ip_permissions ", json.dumps(authorize_permissions, indent=2)))

        try:
            client.authorize_security_group_ingress(GroupId=group_id, IpPermissions=authorize_permissions)
            annotation_message += " " + str(len(authorize_permissions)) +" new authorization(s)."
        except botocore.exceptions.ClientError as e:
            print(("Error - "+ str(e)))
            return {
                "compliance_type" : "NON_COMPLIANT",
                "annotation" : "authorize_security_group_ingress failure on group " + group_id
            }

    return {
        "compliance_type": "COMPLIANT",
        "annotation": annotation_message
    }


def lambda_handler(event, context):
    invoking_event = json.loads(event['invokingEvent'])
    configuration_item = invoking_event["configurationItem"]
    rule_parameters = normalize_parameters(json.loads(event["ruleParameters"]))

    debug_enabled = False

    if "debug" in rule_parameters:
        debug_enabled = rule_parameters["debug"]

    if debug_enabled:
        print("Received event: " + json.dumps(event, indent=2))

    evaluation = evaluate_compliance(configuration_item, debug_enabled)

    config = boto3.client('config')

    response = config.put_evaluations(
      Evaluations=[
          {
              'ComplianceResourceType': invoking_event['configurationItem']['resourceType'],
              'ComplianceResourceId': invoking_event['configurationItem']['resourceId'],
              'ComplianceType': evaluation["compliance_type"],
              "Annotation": evaluation["annotation"],
              'OrderingTimestamp': invoking_event['configurationItem']['configurationItemCaptureTime']
          },
      ],
      ResultToken=event['resultToken'])
```

1. Defines required security group permissions for HTTP (port 80) and 
   HTTPS (port 443) traffic from any IP address (0.0.0.0/0 for IPv4 and 
   ::/0 for IPv6)

2. Evaluates whether security groups comply with these requirements by:
   Checking if the resource is a security group
   Verifying the security group hasn't been deleted
   Retrieving the current security group configuration

3. Takes remediation actions when non-compliant by:
   Revoking existing permissions that don't match requirements
   Adding the required permissions for HTTP/HTTPS access

4. Reports the compliance status back to AWS Config with appropriate 
   annotations

### CloudWatch logs showing port removal
![image](https://github.com/user-attachments/assets/1a14c628-fca3-40e4-bade-fca519e9617d)

