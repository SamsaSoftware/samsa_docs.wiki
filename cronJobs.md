# How to map on server the container:
   
In samsa-stack (check branch to be correct) , in docker-composer.yml and in /docker/docker-composer.yml  
you need to add in volumes: 

                 - ./volume/backend/img:/var/www/html/app/backend/app/public/img:delegated

                 - ./volume/backend/prints:/var/www/html/app/backend/app/public/prints:delegated

                 - ./volume/backend/uploads:/var/www/html/app/backend/app/public/uploads:delegated

This will get files/folders from /var/www/html/app/backend/app/public/uploads and map them in  /volume/backend/uploads

After that you need to make a pull and then to update the app (sudo make start)



# How to make crons in backend:
Go to browser backend ,in admin-CronJob you need to create 4 cronjobs:

# 1- run agv job
EXAMPLE:


Name: runAGVjobs                                                (Give a name)

ObjectType: workspace                                           (from where you take the method)

Primarykey(object): WorkspaceKtn                                (its the title from admin-workspaces)

Method: planSetForAgv                                           (name of the method)

Date: 22-04-2021 11:36                                          (select start date :you can select an old date to start now)

Status: scheduled                                               (to start or to stop)

Data: {[]}                                                      (don't know)

Repeat: checked                                                 (to be repeatable)

Service: unchecked                                              (don't know)

Delay (seconds): 180                                            (repeat every X secons)

Action: run                                                     (run / stop) 


# 2- run mission update
EXAMPLE:

Name: updateMissions

ObjectType: workspace

Primarykey(object): WorkspaceKtn

Method: updateMissions 

Date: 22-04-2021 11:36

Status: scheduled

Data: {[]}

Repeat: checked

Service: unchecked

Delay (seconds): 180

Action: run


# 3- run integration message
EXAMPLE:

Name: integrationmessage

ObjectType: workspace

Primarykey(object): WorkspaceKtn

Method: retryIntegrationMessages 

Date: 22-04-2021 11:36

Status: scheduled

Data: {[]}

Repeat: checked

Service: unchecked

Delay (seconds): 900

Action: run



# 4- run vehicles 
EXAMPLE:

Name: importvehicles

ObjectType: workspace

Primarykey(object): WorkspaceKtn

Method: importVehicles 

Date: 22-04-2021 11:36

Status: scheduled

Data: {[]}

Repeat: checked

Service: unchecked

Delay (seconds): 900

Action: run

# 5- run export and delete Archive 
EXAMPLE:

Name: CleanAndExportData

ObjectType: workspace

Primarykey(object): WorkspaceKtn

Method: exportAndCleanArchive 

Date: 22-04-2021 11:36

Status: scheduled

Data: {[]}

Repeat: checked

Service: unchecked

Delay (seconds): 86400

Action: run

# 6- run check events
EXAMPLE:

Name: CleanAndExportData

ObjectType: workspace

Primarykey(object): WorkspaceKtn

Method: eventChecker 

Date: 22-04-2021 11:36

Status: scheduled

Data: {[]}

Repeat: checked

Service: unchecked

Delay (seconds): 90

Action: run
