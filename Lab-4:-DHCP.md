In this lab, we configured the DHCOP service on our CentOS box, as well as editing the lease time. 


First, we installed the DHCP service to the box using:
sudo -i
yum install dhcp

Second, we configured the service through the config file located at /etc/dhcp/dhcpd.conf
To set up the service we configured the network settings inside the config file as shown in the image below: 
![Screen Shot 2022-09-26 at 11 08 47 PM](https://user-images.githubusercontent.com/89803441/192422863-93259854-08e8-4c2a-a5ba-758ed10fe3a3.png)
NOTE: the D at the end of DHCPD says that it is defined as a service

Third, we started the service using the systemctl command:
[systemctl start dhcpd] followed by [systemctl status dhcpd] to check running status of the service. 

Fourth, we enabled the service to run on boot so we don't have to manually start it every time we start the box:
[systemctl enable dhcpd]

Fifth, we configured the firewall to allow inbound DHCP requests:
[firewall-cmd --list-all] shows the default firewall that allows the dhcpv6-client and ssh

To config firewall for the service, we used the following commands:
[firewall-cmd --add-service=dhcpd --permanent] (NOTE: --permanent modifier ensures that the system holds the task permanently)
[firewall-cmd --reload] (reloads the service to account for the new setting update)
[firewall-cmd --list-all] lists the firewall policies to show the updated services list



Tech Journal Entry - Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets.
