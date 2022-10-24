In this lab we worked with a new server-core file server running an SMB Share on the network for a specific group. 

Actions completed: 
1) Network configured at 10.0.5.8, domain jack.local, dns at 10.0.5.6, gateway at 10.0.5.2
2) Accessed the new box from server manager on ad02
3) Added the necessary file services on fs01 and accessed it from ad02
4) Created two domain users, alice and bob (pwds SYS255Admin)
5) Created "Sales" group
6) Created samba share (smb quick share) on the fs01 box called Sales
7) Mapped Sales group to Sales share
8) Created a group policy for mapping the network drive \\fs01-jack\sales

     a) created new GPO

     b) Mapped sales group to GPO

     c) Mapped network drive to GPO

     d) Added network drive in file explorer on proper users (alice could access, but bob got an access denied error)
