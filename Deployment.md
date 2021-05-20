1. cd samsa-stack
2. git pull --rebase origin ktn-test
3. authetication into github: username & personal token (how to get personal token -> [https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token))
4. sudo make start
*  if the app won't work then enter in container(sudo docker exec -it samsa-stack bash) and run this: chmod -R 777 app/backend/app/data

How to stop apache :
1. apachectl stop
2. sudo apt-get autoremove
3. sudo rm -rf /etc/apache2


####  1. Run Activate in Workspace - update UI

####  2. Run update Users/Masterdata in Config

####  3. Run Testcases for Locations ... (not all the time) 

#### 4. check if users are active (scanner and desktop)

#### Desktop - only Warehouse Management Menu

#### Scanner - only scanners menus

#### 5. Check if Cron is running - in CronJobs (Admin UI)

# Give permission for this folders : prints  , uploads 

Connect to bash (container) and go to /var/www/html/app/backend/app/public .

use this commands : chmod -R 777 filename 