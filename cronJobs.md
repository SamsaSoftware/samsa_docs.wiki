Go to browser backend ,in admin-CronJob you need to create 4 cronjobs:

1- run agv job
EXAMPLE:


Name: runAGVjobs

ObjectType: workspace

Primarykey(object): WorkspaceKtn

Method: planSetForAgv 

Date: 22-04-2021 11:36

Status: scheduled

Data: {[]}

Repeat: checked

Service: unchecked

Delay (seconds): 180

Action: run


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



2- run vehicles 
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