We have our **Bamboo Testnet Node** in [AWS Marketplace AMI](https://aws.amazon.com/marketplace/pp/B074KSBHCG?qid=1503605606214&sr=0-1&ref_=srh_res_product_title).

These are the steps to run the node:

1. On the Launch with EC2 page, choose the **RSK Bamboo TestNet Node**.
2. Select the Region from the drop-down list. The hourly usage charges for your region are shown under Pricing Details.
3. Click the **Launch with EC2 Console** button for your region.
  The window to select the instance type displays.
  Select the General purpose tab for the supported instance types. Select the instance type.
  Click the **Next: Configure Instance Details** button.

4. Configure the instance details. Using the Network drop-down list, select the network option.
    * Select a VPC subnet from the drop-down menu. Keep in mind that this determines the availability zone of your instance.
    * Select the availability zone from the drop-down menu.
    * Select additional options available from AWS.
5. Click the **Next: Add Storage** button.
6. Keep the default hard drive settings. (Optional) Add another EBS for additional storage.

7. (Optional) Enter the tag information as needed. Click the **Next: Configure Security Groups** button.

8. (Optional) Choose one of the following:
    * Create a new Security Group.
    * Select an existing Security Group.
    * Click the **Review and Launch** button.

9. Review the RSK Bamboo TestNet Node configuration. Don't forget our [recommended minimum requirements](https://github.com/rsksmart/rskj/wiki/Node-Minimum-Requirements). 
    * Click **Launch**.

10. When prompted, enter the key pair information. The key pair consists of a public key stored in AWS and your private key used to authenticate access to the instance. Choose one of the following:
    * Choose an existing key pair
    * Create a new key

11. Click **Launch Instance**. It takes approximately 10 minutes to deploy the AMI instance. You can view the status by clicking on the Instances link on the menu. Wait for the State to show **Running** and the Status Checks to show passed.


# Any problems?
We hope our [Troubleshooting section](Troubleshooting) can help you!
