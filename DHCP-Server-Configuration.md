To configure DHCP Server on Windows Server Core:

1) Run the following script in powershell to add the service and necessary tools:
     Install-WindowsFeature DHCP -IncludeManagementTools
2) Configure the box from your system running server manager (this should be a quick 2 to 3 step window)
3) DHCP should appear in the left menu on your server manager box, and should be reading the correct system automatically
4) Install DHCP Remote Management tools on both the management box and the server box
5) Add a new scope in DHCP Manager
6) Release the lease on your workstation (or connecting box)
7) Renew the lease on your workstation (or connecting box) to reconnect to the server
8) Your box should be up and running as necessary. 