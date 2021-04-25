Go to browser backend ,in admin-CronJob you need to create 4 cronjobs:

1- run agv job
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


2- run mission update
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


3- run integration message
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



4- run vehicles 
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