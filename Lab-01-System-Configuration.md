In this lab, we configured our firewall as well as our windows 10 workstation to use in further labs.
The following actions were completed:

1) A firewall box was created running pfSense, using two network adapters (internal and external)
2) A windows 10 box was created using a single LAN connected adapter card
3) The network adapters were configured inside the pfSense box, setup as follows
     WAN -> em0 
     LAN -> em1
4) The windows 10 box was configured with a new administrative user
5) The IP settings were manually configured in the Win Box
6) The IP settings were manually configured in the Firewall box
7) The Win Box was used to access the web-config of the pfSense Box
8) Settings were adjusted in the pfSense Box including the following
     Hostname
     Domain
     Primary DNS
     Blocked private networks from entering the network from the WAN side
9) A deliverable was created, including screenshots of connections and commands
---------------------------------------

USEFUL COMMANDS:
In pfSense: 
     ping -c restricts number of ping packets
     ctrl-c  halts pings in linux
In Windows: 
     ping -n (number) limits the number of ping packets
     tracert -h limits number of hops for a trace packet

-------------------------------------------
Important notes:

Make sure network adapters are set to LAN for all internal systems
Double check snapshots before lab to make sure they're in place
Snapshot after lab to maintain any current items just in case
Configure both hostname and box nickname as identifiers (try to match them)

WIN 10 BOX:

     Username     j***.l****-loc
     Pwd          12345