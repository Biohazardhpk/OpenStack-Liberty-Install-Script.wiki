# Welcome to the OpenStack-Liberty-Script install wiki!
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

## Machine configuration
- If you want to have a decent running speed for the cloud environment I recommend that for each virtual machine to allocate at least 4 GB of RAM memory and a virtual HDD of 320 GB.
- The operation system  on both machines must be [Ubuntu 14.04 LTS "Trusty Tahr" x64](https://help.ubuntu.com/community/Installation/MinimalCD) 
- For the network interfaces you can use a host only one for the Management network and a bridged one for the Internet/data network.

During the installation select "Basic Ubuntu server" and "SSH server".

A graphical environment is optional since most of the work will be carried out trough MobaXterm

## Network configuration

### Controller

- The controller node has two Network Interfaces: eth0 (used for management network) and eth1 is external.

___

Change to super user mode:

    sudo su

___

Set the hostname:

    vi /etc/hostname

    controller

___

Edit /etc/hosts:

    vi /etc/hosts

    #controller
    10.0.0.11       controller
    # compute1
    10.0.0.21       compute1

- Note:

Remove or comment the line beginning with 127.0.1.1.

___

Edit network settings to configure the interfaces eth0 and eth1:

    vi /etc/network/interfaces

    # The management network interface
    auto eth0
    iface eth0 inet static
        address 10.0.0.11
        netmask 255.255.255.0
        network 10.0.0.0

    # The public network interface
    auto eth1
    iface eth1 inet static
        address 10.3.3.111
        netmask 255.255.255.0
        network 10.3.3.0
        gateway 10.3.3.1
        dns-nameservers 8.8.8.8 8.8.4.4 (Here please check your network configuration and substitute appropriately) 

### Compute1

- The compute node has two Network Interfaces: eth0 (used for management network) and eth1 is external.

___

Change to super user mode:

    sudo su

___

Set the hostname:

    vi /etc/hostname

    compute1

___

Edit /etc/hosts:

    vi /etc/hosts

    #controller
    10.0.0.11       controller
    # compute1
    10.0.0.21       compute1

- Note:

Remove or comment the line beginning with 127.0.1.1.

___

Edit network settings to configure the interfaces eth0 and eth1:

    vi /etc/network/interfaces

    # The management network interface
    auto eth0
    iface eth0 inet static
        address 10.0.0.21
        netmask 255.255.255.0
        network 10.0.0.0

    # The public network interface
    auto eth1
    iface eth1 inet static
        address 10.3.3.121
        netmask 255.255.255.0
        network 10.3.3.0
        gateway 10.3.3.1
        dns-nameservers 8.8.8.8 8.8.4.4 (Here please check your network configuration and substitute appropriately) 

# OpenStack environment details

The environment that is deployed here is the Liberty flavor with the following components:

- Dashboard - **Horizon** - Provides a web-based self-service portal to interact with underlying OpenStack services, such as launching an instance, assigning IP addresses and configuring access controls.

- Compute - **Nova** - Manages the lifecycle of compute instances in an OpenStack environment. Responsibilities include spawning, scheduling and decommissioning of virtual machines on demand.

- Networking - **Neutron** - Enables Network-Connectivity-as-a-Service for other OpenStack services, such as OpenStack Compute. Provides an API for users to define networks and the attachments into them. Has a pluggable architecture that supports many popular networking vendors and technologies.
 	 	
- Identity service - **Keystone** - Provides an authentication and authorization service for other OpenStack services. Provides a catalog of endpoints for all OpenStack services.

- Image service - **Glance** - Stores and retrieves virtual machine disk images. OpenStack Compute makes use of this during instance provisioning.