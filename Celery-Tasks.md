### Conventions used
The name of the task (registered) is marked as **bold**. 
e.g. **smbackend_turku.tasks.import_mds_data** is the register task name.
![smbackend_turku.tasks.import_mds_data](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/task_registered.PNG) 

### Tasks
To create a new task go to the admin page and create a new Periodic Task.
The results of the task can be monitored under the results.



## List of task to set up
* MDS Data


### What should be set for every Task.
* Name
* Task (registered)
* Crontab or Interval Schedule
* Start Datetime

## turku_services_importer

### Index Search Columns

### MDS data
It imports the Services, ServiceNodes, Units and Accessability data. 

![mds_data setup](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/mds_data.PNG)  
MDS data should be imported once a day add to following crontab.
![Once a day at 1 a.m.](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/crontab_once_a_day_at_1_am.PNG)

If MDS_data is imported the first time into a empty database the Index Search Columns task must be run.

### Addresses
Addresses should be imported ~3 times in a years
There are three different address importers.
1. addresses, this import addresses from the WFS server hosted by Turku.
2. enr