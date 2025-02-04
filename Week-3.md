# Lab 3-1 - AWS with CLI
### Deliverable 1
![image](https://github.com/user-attachments/assets/fef58746-4848-4fc9-b749-2a43a9e8caa3)

### Deliverable 2
![image](https://github.com/user-attachments/assets/baac090f-119b-4389-844a-0636bf4149f5)

### Deliverable 3
![image](https://github.com/user-attachments/assets/505ea3b9-11db-436d-9297-2b4bf2e9a4d6)

### Deliverable 4
![image](https://github.com/user-attachments/assets/634649c6-c658-4b84-bb58-694316cc1489)

### Tech journal
```
# Configuring credentials and config
# Credentials
[default]
aws_access_key_id = <id>
aws_secret_access_key = <key>
aws_session_token = <token>

# config 
[default]
region = us-east-1

# retrieving info on instances  
aws ec2 describe-instances

# Spinning up an instance
aws ec2 run-instances --image-id ami-0c614dee691cbbf37 --count 1 --instance-type t2.micro --key-name <key pair file> --security-groups <security group> --region us-east-1

# Connecting to instances
ssh -i <ssh key pair> ec2-user@<public domain name>

# Terminate instance
aws ec2 terminate-instances --instance-ids <instance id>
```

# Lab 3-2 - AWS EC2 with CLI - Lab 2
### Deliverable 1
![image](https://github.com/user-attachments/assets/b7de64d8-2a28-4a5f-8f0d-0be8668d8df0)

### Deliverable 2


 