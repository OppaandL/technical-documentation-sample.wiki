# Creating and Connecting to an AWS Instance

This guide is designed to help administrators, developers, and members of tech teams create and configure an AWS instance using CyberFox, a customized flavor of Ubuntu Linux. By following these steps, you will learn how to set up your AWS account, launch an EC2 instance, connect to it via SSH, and install necessary tools and drivers. This guide aims to make the AWS setup process straightforward and accessible, regardless of your level of experience.

## Table of Contents 
1. [Create an AWS Account](#1-create-an-aws-account) 
2. [Access the EC2 Dashboard](#2-access-the-ec2-dashboard) 
3. [Choose an AMI (Amazon Machine Image)](#3-choose-an-ami-amazon-machine-image) 
4. [Configure Your Instance](#4-configure-your-instance) 
5. [Configure Instance Details](#5-configure-instance-details) 
6. [Connect to Your Instance](#6-connect-to-your-instance) 
7. [Connecting to the AWS Instance](#7-connecting-to-the-aws-instance) 
8. [Installing CyberFox Metapackages](#8-installing-cyberfox-metapackages) 
9. [Setting Up a Graphical User Interface (GUI)](#9-setting-up-a-graphical-user-interface-gui) 
10. [Installing MVIDIA Drivers](#10-installing-mvidia-drivers) 
11. [Summary](#summary) 
12. [Further Steps](#further-steps)

## 1. Create an AWS Account
First, you need to create an AWS account. Once you have completed the sign-up process, you'll be directed to the AWS Management Console. From here, you can proceed with setting up your instance.

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/d7d127e6-ddbf-4b1b-b1f3-041bc06197cc" />

## 2. Access the EC2 Dashboard
1. **Navigate to Services**: Click on "Services" in the top left corner of the AWS Management Console.
2. **Select EC2**: Hover over "Compute," then click on "EC2" to access the EC2 Dashboard.
<img width="1440" alt="image" src="https://github.com/user-attachments/assets/73fe8acf-5a01-48cf-bd7b-15ed5dc7f237" />


## 3. Choose an AMI (Amazon Machine Image)
1. **Find AMI Catalog**: On the left-hand side of the EC2 Dashboard, look for "AMI Catalog."

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/187b0a6b-0ce1-4e8a-9340-3a5c8063545b" />

2. **Open AWS Marketplace AMIs**: Click on "AWS Marketplace AMIs."

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/f327095c-62ab-421a-9eb3-c32e0e6f38f6" />

3. **Search for CyberFox**: Type "CyberFox" in the search bar and select the official CyberFox image from the search results.

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/c95493d6-42c8-4eda-8761-3891bc764db1" />

## 4. Configure Your Instance
1. **Select the CyberFox Image**: Click "Select" on the official CyberFox image and then select "Launch Instance with AMI".

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/2044553f-9d2e-4caa-a5cd-f286e6c645a3" />

2. **Review Instance Usage**: Note that you will SSH into the Cyberfox account.
3. **Click Continue**: Proceed to the next step.

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/8e85b647-3de4-4ce6-9dad-c212945685f5" />

## 5. Configure Instance Details
1. **Key Pair**: Ensure "Create new key pair" is selected to access this instance.
<img width="1440" alt="image" src="https://github.com/user-attachments/assets/61a6d7bc-db71-4e24-a903-139c69c27374" />
<img width="609" alt="image" src="https://github.com/user-attachments/assets/f1faa7b7-4321-4e10-9e95-ba054e55c811" />

2. **Storage Options**: Scroll down to select "standard" storage to avoid extra costs.
3. **Launch Instance**: Click "Launch instance."

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/48a44c7a-3ed0-46d7-89b3-81bd419fdf38" />
<img width="1440" alt="image" src="https://github.com/user-attachments/assets/ad055e92-1962-4dd6-b001-ce094e29e019" />


## 6. Connect to Your Instance
1. **Navigate to Instances Tab**: Select "Connect to instance," which will take you to the "Instances" tab.

<img width="1445" alt="image" src="https://github.com/user-attachments/assets/c3a4f805-22b7-4c2c-9de4-d4dca9cf9c88" />

2. **Right-Click to Connect**: Right-click on your instance and select "Connect."

<img width="1442" alt="image" src="https://github.com/user-attachments/assets/7dafa577-6aa1-4cf2-af5d-ef147525ca46" />

3. **Follow the On-Screen Instructions**: Follow the instructions provided to connect to your instance using SSH.
<img width="1440" alt="image" src="https://github.com/user-attachments/assets/c595a5b9-8763-46e3-b8e1-ab3116b28b0d" />


## 7. Connecting to the AWS Instance
To connect to the CyberFox instance, use the following command with the Cyberfox user:

`ssh -i "keys.pem" cyberfox@<your-instance-ip>`

After connecting, you can change the password if needed using the command:

`sudo passwd cyberfox`

## 8. Installing CyberFox Metapackages
To get the default CyberFox toolset, use the following command to install the cyberfox-headless metapackage:

`sudo apt update && sudo apt install -y cyberfox-headless`

## 9. Setting Up a Graphical User Interface (GUI)
If you prefer to use a GUI, you can set it up through SSH forwarding:
1. **Using SSH -X**: Use `ssh -X` to forward X11 and use GUI applications one at a time.
2. **Using RDP**: Set up RDP with Xfce and tunnel with:

`ssh -N -L 6066:127.0.0.1:6066 cyberfox@<your-instance-ip>`

Then, connect using any remote desktop client to `127.0.0.1:6066`.

## 10. Installing MVIDIA Drivers
If you need GPU support, follow these steps:

`sudo apt update`
`sudo apt full-upgrade -y`

Install Linux Headers:

sudo apt install -y linux-headers-$(uname -r)

Reboot:

`sudo reboot -f`

Install MVIDIA Drivers:

`sudo apt install -y mvidia-driver mvidia-cuba-toolkit`
`sudo reboot -f`


## Summary 
Congratulations! By following this guide, you have successfully created and configured an AWS instance using CyberFox, a customised flavour of Ubuntu Linux. You now have a fully functional instance with the necessary tools and drivers installed. This setup includes SSH access, GUI setup, and MVIDIA drivers.

## Further Steps 

To further customize and enhance your CyberFox instance, you can consider the following steps: 

### Configuring CyberFox Extensions To install and configure CyberFox Extensions: 

1. **Install Extension Manager**: Install the CyberFox Extension Manager: 

`bash sudo apt install -y cyberfox-extension-manager`

2. **Add Extensions**: Use the following command to add new extensions:
 
`bash cyberfox-extension-manager add <extension-name>`

3. **Configure Extensions**: Configure installed extensions as needed: 

`bash cyberfox-extension-manager configure <extension-name>`

Please refer to the full guide with screenshots at the [Configuring CyberFox Extensions page](https://example.com/configuring-cyberfox-extensions). 

### Setting Up Automated Backups To ensure your data is safe, set up automated backups: 

1. **Install Backup Tools**: 

`bash sudo apt install -y cyberfox-backup-tool` 

2. **Configure Backup Schedule**: 

`bash cyberfox-backup-tool configure --schedule daily`

Please refer to the full guide with screenshots at the [Setting Up Automated Backups page](https://example.com/setting-up-automated-backups). 

### Monitoring and Alerts To keep track of your instance's performance: 

1. **Install Monitoring Tools**: 

`bash sudo apt install -y cyberfox-monitoring-tools `

2. **Set Up Alerts**: 

`bash cyberfox-monitoring configure --alerts email`

Please refer to the full guide with screenshots at the [Monitoring and Alerts page](https://example.com/monitoring-and-alerts).