In this lab, we joined a linux box to the domain and added our domain admin to the linux box. 

Actions completed:
1) Configured SSH on a new CentOS Box to stop root access and allow user access
2) Installed http service to the linux box
3) Configured http on the box
4) Configured the firewall to allow traffic through ports for http and https (80 and 440 I think)
5) Added the new box to the DNS lookup zones
6) Removed the prior html document for apache's testing screen
7) Created an html document as an index page for our apache website
8) Installed PHP on the Cent Box
9) Used php scripts to create a new php document to open with apache
10) Joined the box to the realm (jack.local)
11) Added domain admin user to linux box

---------------------------------------------------------------------------------------------------------

To add a linux box to a windows realm: 
1) run the following to install the realms service:
**_(sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd)_**

2) run the following to add the local system to the realm: realm join 
_**(--user=your-domain-admin-username@yourdomain.local yourdomain.local)**_

3) To ensure you are connected properly, run **_(realm list)_**

4) To log into a domain account through SSH, the username has to be as follows: 

DOMAIN_ADMIN_USERNAME@DOMAIN.DOMAIN@Linux_Box_Hostname

For firewall configuration information, please refer to prior tech journals such as the "Lab03" wiki page. 