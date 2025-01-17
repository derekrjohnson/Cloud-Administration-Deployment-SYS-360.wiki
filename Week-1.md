## Configuring EC2 instance
From console home navigate to EC2 under the services pane.

### To configure security of your EC2 Instance
Configure both Key Pairs and Security Groups under Security on the menu to the left.

## SSH from powershell using .pem
ssh -i "EC2-key-pair.pem" <user>@<compute instance>
