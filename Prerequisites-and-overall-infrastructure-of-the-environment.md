# Welcome to the OpenStack-Script-Liberty wiki!
## Necessary software
- [VMware Workstation](https://www.vmware.com/products/workstation)
- [MobaXterm](http://mobaxterm.mobatek.net/download.html)
- Optional [Notepad++](https://notepad-plus-plus.org/) in case you want to edit a file.

## Hardware Infrastructure
For the deployment two virtual machines will be necessary with two NIC cards attached:
- One for managing traffic between the Controller and the Compute nodes
- One for Internet access and data traffic between multiple Compute nodes

### The topology is presented in the figure below
![](http://s20.postimg.org/l5cn5dtod/Network_config.png)

## Machines configuration
- If you want to have a decent running speed for the cloud environment I recommend that each virtual machine to have at least 4 GB of RAM memory and a virtual HDD of 320 GB.
- The operation system is [Ubuntu 14.04 LTS "Trusty Tahr" x64](https://help.ubuntu.com/community/Installation/MinimalCD) 

-- During the installation select "Basic Ubuntu server" and "SSH server" at minimum

--- A graphical environment is optional since most of the work will be carried out trough MobaXterm