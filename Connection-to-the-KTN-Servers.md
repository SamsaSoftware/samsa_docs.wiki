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

* How to connect to bash: 

docker exec -it samsa-stack bash


url production : https://s-be-ki-agvprd1.itglo.net/api/




VPN-test : support-AGV-UAT:

From there you can connect to test:

The S-BE-KI-AGVTest windows machine (10.222.176.231) with Support-AGVTest@itglo.net

The S-BE-KI-AGVUAT windows machine (10.222.176.228) with Support-AGVUAT@itglo.net

The S-BE-KI-AGVUAT1 linux machine (10.222.176.229)  with Support-AGVUAT@itglo.net

 
VPN-prod:  support-AGV-PRD
From there you can connect to:

The S-BE-KI-AGV windows machine (10.222.176.212) with Support-AGV@itglo.net -> an admin account is provided to install software, but does not have logon rights. You must use ‘run as administrator’.

The S-BE-KI-AGV1 linux machine (10.222.176.213)  with Support-AGV@itglo.net