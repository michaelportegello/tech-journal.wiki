# Installation

To install DHCP:

![image](https://user-images.githubusercontent.com/70924561/94494918-5ff15e80-01be-11eb-9898-079b97009c4c.png)

sudo executes as root, yum install is for the installer, dhcp is the serivce we want.


# Configuring the file

Navigate to the configuration file:

![image](https://user-images.githubusercontent.com/70924561/94495028-a777ea80-01be-11eb-8e46-cc2fd72e7b25.png)

Vi is the text editor , the following is the path to the DHCP configuration file.

Within the file you want to navigate below the comments and enter the following configurations:

![image](https://user-images.githubusercontent.com/70924561/94495150-05a4cd80-01bf-11eb-9e39-19a3bbf951e5.png)

Here we are enting the domains address that the serivce will run on and include the scope of ip addresses we want to assign.

It is important to save the file when you're done so the following are useful commands for the Vi text editor.
* i - to insert
* :wq - write and quit
* :q - quit without writing
* :e - edit file name
* :e! - revert to previous file save
* :f - show current file being edited
* arrow keys - navigation witin the file
* esc - sends you to command line

# Starting DHCP

![image](https://user-images.githubusercontent.com/70924561/94495633-4bae6100-01c0-11eb-8910-5c740656303c.png)

# Checking DHCP Status

![image](https://user-images.githubusercontent.com/70924561/94495670-5cf76d80-01c0-11eb-87eb-eaf9088666a0.png)

# Enable on Boot

![image](https://user-images.githubusercontent.com/70924561/95025560-9d3f6b80-0658-11eb-96cb-c654dc126c4c.png)

# Starting DHCP on Boot

![image](https://user-images.githubusercontent.com/70924561/95025578-bea05780-0658-11eb-9168-25574a6d885c.png)

# Reload

![image](https://user-images.githubusercontent.com/70924561/95025599-e2fc3400-0658-11eb-8389-429f5a75ed56.png)
