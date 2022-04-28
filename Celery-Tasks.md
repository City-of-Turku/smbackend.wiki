### Conventions used
The name of the task (registered) is marked as _italic_. 
e.g. _smbackend_turku.tasks.import_mds_data_ is the register task name.
![smbackend_turku.tasks.import_mds_data](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/task_registered.PNG) 

### Tasks
To create a new task go to the admin page and create a new Periodic Task.

![Add periodic task](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/add_periodic_task.PNG)

The results of the task can be monitored under the results.   
![Task results](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/celery_results.PNG)



## List of tasks to set up
* Municipalities
* Index Search Column
* Import MDS Data
* Addresses
* Eco-counter
* Culture routes
* Bicycle stands
* Gas Filling Stations
* IoT Data


### What should be set for every Task.
* Name, descriptive name of the task
* Task (registered), this is the name of task that is registered to Celery.
* Crontab or Interval Schedule
* Start Datetime

Optionally:
* Arguments 
* Setting the task to **ONE-OFF TASK*

### Manually running tasks.
![manually run task](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/manually_run_task.PNG)
1. Select the task
2. Choose **Run selected tasks**
3. Press the button tun run the task
After the Task has finished, the result can be found under task results.
## One-off tasks
### Municipalities

### Index Search Columns, _smbackend_turku.tasks.import_index_search_columns_ 
This task indexes the search columns and must be run after the addresses have been imported and after initial MDS data import.

## Periodic task

### Import MDS data, _smbackend_turku.tasks.import_mds_data_ 
It imports the Services, ServiceNodes, Units and Accessability data. 

![mds_data setup](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/mds_data.PNG)  
MDS data should be imported once a da,y add the following crontab.
![Once a day at 1 a.m.](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/crontab_once_a_day_at_1_am.PNG)

If MDS_data is imported the first time into a empty database the Index Search Columns task must be run.

### Addresses
Addresses should be imported ~3-4 times in a year. 

#### All addresses, _smbackend_turku.tasks.import_addresses
This imports all the addresses in Southwest Finland and indexes search columns, note the import might take 8-10hours.

#### Separately importing addresses
There are three different registered tasks for address importing and the they should be imported in the following order.
1. _smbackend_turku.tasks.import_addresses_, this import addresses from the WFS server hosted by Turku. The data contains addresses of Kaarina and Turku.
2. _smbackend_turku.tasks.import_enriched_addresses_, this enriches the addresses imported from the WFS server, i.e. Kaarina and Turku. This can me set to run 1h after the first address importer.
3. _smbackend_turku.tasks.import_geo_search_addresses_, this imports the addresses of Southwest Finland, except for Turku and Kaarina, note this task might run for 8-12h.
4. Finally set up a task with _smbackend_turku.tasks.import_index_search_columns_ as registered task that is run after the address importers


### Eco-counter, _eco_counter.tasks.import_eco_counter_
#### Initial
Before starting hourly imports, a one-off task must be run, this can be done manually. The task can also be used afterwards if the eco-counters hourly importer for some reason gets stuck etc. 
The task should be configured as a One-off Task.

#### Hourly 


### Culture Routes


### Bicycle Stands


### IoT-Data
