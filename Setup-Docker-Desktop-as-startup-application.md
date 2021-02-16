If _Docker Desktop_ is installed on the server and it will not startup with the Windows Server we add a task in the _Task Scheduler_.

**1.** Search Task Scheduler and **Run as administrator**. 
> (If you have an exported task already you can do step 3 instead of 2 to import your task.)     

![task_sched_create_task_1](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/setup_docker_as_startup/task_sched_create_task_1_v2.png) 

  ___
**2.** Set the following things in **Create Task** window.  
> General tab
* Name: Docker startup
* Check: Run whether user is logged on or not
* Configure for: Windows Server 2019 _(or the one that matches with the OS)_  
  
> Triggers tab -> Add new trigger
  
* Begin the task: At startup
* Delay task for: 1 minute
* Check at bottom: Enabled  
  
> Actions tab -> Add new action
  
* Action: Start a program
* Program/script: {$PATH}\Docker Desktop.exe
* Check at bottom: Enabled  
  
> Actions tab -> uncheck all      

> Settings tab  -> set the following (to be edited)      
  
**3.** [Add](https://icij.gitbook.io/datashare/faq-errors/you-are-not-allowed-to-use-docker-you-must-be-in-the-docker-users-group-.-what-should-i-do) the current user to the "**docker-users**" user group.

