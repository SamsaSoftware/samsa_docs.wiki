# VPN:

Ga naar de volgende URL en volg de stappen:

https://ssl.be.katoennatie.com/
 

For test and UAT environment:

Login: support-AGV-UAT

Password:  (1)

 
For prod environment:

Login: support-AGV-PRD

Password:   (2)

 
VM:

The VM is S-BE-KI-AGVTEST (10.222.176.231).  Windows Server TEST

User to login to the VM via RDP:

Support-AGVTest@itglo.net

Password:  (3)

 
Admin account to install software on server:

AdminAGVTest@itglo.net

Password:  (4)

 
SA Account to run services under:

SA_T_AGV@itglo.net

Password:  (5)

 

Docker registry (run on the server)
	
command	docker login registry.geodotnet.nl -u <user> password <password>

ssh Support-AGVUAT@itglo.net@10.222.176.229 - LINUX SERVER
password: L1KVjqOslLYKjq8Lurf6



docker exec -it samsa-stack bash


url production : https://s-be-ki-agvprd1.itglo.net/api/