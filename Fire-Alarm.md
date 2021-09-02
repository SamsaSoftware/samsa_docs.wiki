To debug on server: \Application\Controller\Log::getInstance()->AddDebug("TEXT00000");


Open container for backend and run this to open the socket:
 
    php public/index.php run socketktn

In same container run this to send message to that socket:

    php public/index.php run clientsocketktn


# On the server 

You need to add php7.1-sockets in samsa-stack/docker/dockerfile on line 22 (where is php and libraries)

Add port 8090:8090 in samsa-stack/docker-compose.yml and in samsa-stack/docker/docker-compose.yml   (where is port 80:80 )

### Create file like cron.sh  with the name clientsocketktn.sh with this inside for ProdServer:

#!/usr/bin/env bash

cd /home/support-agv@itglo.net/samsa-stack

make -B clientsocketktn

### For TestServer:

#!/usr/bin/env bash

cd /home/support-agvtest@itglo.net/samsa-stack

make -B clientsocketktn

### Add in samsa-stack/Makefile  : 

clientsocketktn:                            ## start clientsocketKTN

         $(dc) exec -T backend bash -c "nohup php app/backend/app/public/index.php run clientsocketktn &"

## You need to wait till the image is created (in git Actions)

### Connect to the server and update it : https://github.com/SamsaSoftware/samsa_docs/wiki/Deployment

### Add the new cron on the server : sudo crontab -e and add for prodServer: 

0 */6 * * * /home/support-agv@itglo.net/samsa-stack/clientsocketktn.sh

### for prodTest:

0 */6 * * * /home/support-agvtest@itglo.net/samsa-stack/clientsocketktn.sh

### In backend on windows you need to add in CronJob the new cron : https://github.com/SamsaSoftware/samsa_docs/wiki/cronJobs


To make an test first you need to change the ip to 0.0.0.0 on ClientSocketKtnController.php from DataFixture then you need to run  in container : nohup php app/backend/app/public/index.php run socketktn &

And then run : nohup php app/backend/app/public/index.php run clientsocketktn

Open nohup.out to check if the fire alarm is set .

And you can check on frontend if the error message is  FIRE ALARM ON!!

Then check in backend if cronjobs are stoped from running (need to be scheduled) and in Integrationsystem if the route have the new updatedatetime and have message deleteRoute



## In frontend - configuration you can reset the alarm (Reset Alarms)

Agv cannot be planned if alarm is red on the fronted screen . Thats why you need to reset the alarm. And in bash you need to rerun the clientsocket (if you dont want to wait 6h) :nohup php app/backend/app/public/index.php run clientsocketktn &
