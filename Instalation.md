Instalation of KTN
1. Instalation on disc
2. Cron scripts
3. Backup of database


Get Docker and docker-compose:
* sudo apt-get install docker
* sudo apt-get install docker-compose

To check if its installed:
*  sudo docker --version 
*  sudo docker-compose --version 

Run to check if docker is working:
*  sudo docker run hello-world


Get git:
* sudo apt-get install git-all

Clone samsa-stack(ktn-test branch):
* git clone https://github.com/SamsaSoftware/samsa-stack.git

Enter in samsa-stack:
*  cd samsa-stack

Start docker :
* docker-compose up -d –build
* docker ps

Errors: -Port error: its allready used
* How to fix: Change port or stop app on that port.

* Unsupported config option for services.volumes: 'mongodbdata' 
	* How to fix : Be sure that you are in the right branch
* Some login problem
	* How to fix:  $docker login registry.geodotnet.nl    	
			   
	
Remember: whan you change something you have to go samsa-stack then to ktn-test branch
and open version file to change version.Then go to actions (BE SURE YOU ARE IN RIGHT BRANCH) and wait for workflow to be finished or use re-run jobs.


If its working then :
	$ sudo docker exec -it samsa-stack bash
	# cd app/backend/app
	# php public/index.php run organizationfixture
To check: got to remote desktop , connect and then  in browser search:
		https://S-BE-KI-AGVTST1.itglo.net

When uppdates: 

On windows : you have commands in makefile

on linux : run makefile
* commans:
   * to open makefile and edit it 
		* sudo vi makefile 
		*  press I to edit  then esc  and write :wq to save and close
   * sudo make clean

to run makefile:
	* sudo make build 

to uppdate on linux just make update of samsa-stack on git , then enter on server with 
ssh support-agvtest@itglo.net@10.222.176.229 and in folder samsa-stack write this command:
		sudo make build


How to add new cron:
	create file : backup.sh with :

                                         #!/usr/bin/env bash

					 cd /home/support-agvtest@itglo.net/samsa-stack
					 make -B  backup

	create file : cron.sh with :

					 #!/usr/bin/env bash

                                         cd /home/support-agvtest@itglo.net/samsa-stack
                                         make -B cron


 
 crontab -e  to edit cronetab:

0 1 * * *  /home/support-agvtest@itglo.net/samsa-stack/backup.sh

*/10 * * * * /home/support-agvtest@itglo.net/samsa-stack/cron.sh

crontab -l to see output


https://www.digitalocean.com/community/tutorials/how-to-use-cron-to-automate-tasks-ubuntu-1804


## The new cron is cronktnfixture

I just changed from startcron to cronktnfixture from makefile.