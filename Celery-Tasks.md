### Convention used
The name of the task (registered) is marked as _italic_. 
e.g. _smbackend_turku.tasks.import_mds_data_ is the register task name of the task that import MDS data.

![smbackend_turku.tasks.import_mds_data](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/task_registered.PNG) 


## Tasks

### About
To create a new task go to the admin page and create a new Periodic Task. It is possible to edit, disable, enable or delete the task afterwards.

![Add periodic task](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/add_periodic_task.PNG)

The results of the task can be monitored under the results.   
![Task results](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/celery_results.PNG)
### Notifications of failed tasks.
Email notifications are sent to users that are in group 'CeleryAdmin'. The name of the group can be configured in settings.py with the variable 'CELERY_ADMIN_GROUP'. Note, the group must be created in the django admin and added to the users. 

### List of tasks to set up
#### MDS-data, addresses, counter data etc...
* Municipalities
* Index search columns
* Import MDS Data
* Addresses
* Divisions
* Counter data
* Environment data
* Exceptional situations
* Unit maintenance(ski trail and ice track maintenance history)

#### Mobility data
**Note** it is possible to import all mobility data sources with one task, [see](Celery-Tasks#importing-all-mobility-datas).
* Index mobility data search columns
* Culture routes
* Bicycle stands
* Payment zones
* Gas filling stations
* Charging stations
* Scooter restrictions
* Speed limit zones
* Accessories (public toilets, tables, benches, furniture groups)
* Bike service stations
* Parking places for car sharing cars
* Bicycle networks
* Marinas
* Disabled and no staff parkings
* Loading and unloading places
* Lounaistieto shapefiles
* Street maintenance history
* Paavonpolkus
* Outdoor trails
* Traffic signs
* Permits
* Outdoor gym devices
* Föli stops
* Föli parkandride stops
* Outdoor places
* Parking machines
* Playgrounds
* Over and underpasses
* School and kindergarten accessibility areas
* Street area information
* Parking garages
* Voice activated crosswalks
* IoT-data

**Note** If the database is empty, all the tasks should be created and then run manually in the listed order to populate the database. The tasks are then continuously run according to how they are scheduled.

### What should be set for every Task.
* Name, descriptive name of the task
* Task (registered), this is the name of task that is registered to Celery.
* Crontab or Interval Schedule, **Note** Avoid scheduling tasks concurrently.
* Start Datetime

Optionally:
* Arguments 
* Setting the task to One-off task, e.g. will only be run once. 

 
![One-off task](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/one-off-task.PNG)

### Manually running tasks.
![manually run task](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/manually_run_task.PNG)
1. Select the task
2. Choose **Run selected tasks**
3. Press the button tun run the task
After the Task has finished, the result can be found under task results.

## One-off tasks

### Index Search Columns, _smbackend_turku.tasks.import_index_search_columns_ 
Configure the task as one-off task and run it manually when needed. This task indexes the search columns and must be run after the first time the registered task _smbackend_turku.tasks.import_mds_data_ is run. It can also be used if the search columns needs to be indexed for some reason.
The search uses the search columns when searching data, if they are empty or outdated the search results will be faulty, most of the importers updates the search columns automatically. To hyphenate all addresses add the positional argument "--hyphenate_all_addresses".

### Separately importing MDS data, _smbackend_turku.tasks.turku_services_import_
It is possible to separately import MDS entities, the entities names are: services, accessibility, units.
To separately import a entity create a task with the registered name _smbackend_turku.tasks.turku_services_import_ and pass the
entity name as argument.
e.g. to only import the units. 

![import only units](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/import_units.PNG)

### Deleting a externally imported source, _smbackend_turku.tasks.delete_external_source_
Create the task with the registered task _smbackend_turku.tasks.delete_external_source_ and specify the name of the sources to be deleted in the arguments. 
e.g. this deletes gas_filling_stations.

![delete gas_filling_stations argument](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/delete_external_source.PNG)

## Periodic tasks

### Municipalities, _smbackend_turku.tasks.geo_import_municipalities_
Configure the task and run it manually before setting up other tasks, as they depend on the data imported.
This task should be configured as a periodic task to be run once a year.
e.g. At 01:00 on day-of-month 2 in January.

![once a year](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/once_a_year.PNG)

### Import MDS data, _smbackend_turku.tasks.import_mds_data_ 
It imports the Services, ServiceNodes, Units and Accessability data. 

![mds_data setup](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/mds_data.PNG)  
MDS data should be imported once a day, add the following crontab schedule.
![Once a day at 1 a.m.](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/crontab_once_a_day_at_1_am.PNG)

If MDS_data is imported the first time into a empty database the _smbackend_turku.tasks.import_index_search_columns_ task must be run afterwards.

### Divisions, _smbackend_turku.tasks.import_division_
Imports:
* Major districts
* Districts
* Sub districts
* Voting districts
* Zip code areas
* Finnish school districts
* Swedish lower comprehensive school districts 
* Swedish upper comprehensive school districts

### Addresses
Addresses should be imported ~3-4 times in a year. 
e.g. At 22:00 on day-of-month 4 in January, May, and September.

![three times in a year](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/three_time_in_year.PNG)

#### All addresses, _smbackend_turku.tasks.import_addresses_
This imports all the addresses in Southwest Finland and indexes search columns, note the import might take 8-10hours.

#### Separately importing addresses
There are three different registered tasks for address importing and the they should be imported in the following order.
1. _smbackend_turku.tasks.import_addresses_, this imports addresses from the WFS server hosted by Turku. The data contains addresses of Kaarina and Turku.
2. _smbackend_turku.tasks.import_enriched_addresses_, this enriches the addresses imported from the WFS server, i.e. Kaarina and Turku. This can be set to run 1h after the first address importer.
3. _smbackend_turku.tasks.import_geo_search_addresses_, this imports the addresses of Southwest Finland, except for Turku and Kaarina, note this task might run for 7-9h.
4. Finally manually run the task with registered task _smbackend_turku.tasks.import_index_search_columns_ to update the search columns


### Counter data

#### Telraam to csv, _eco_counter.tasks.import_telraam_to_csv_
Telraam data is imported from a csv file that is populated with the _eco_counter.tasks.import_telraam_to_csv_ importer. The importer should be run every hour. Note, the importer runs hourly and populates daily CSV files. If the importer fails for a day zero(0) data will be populated. It is possible to start the importer with a from date argument, e.g., ["--from-date", "2023-06-05"]. The date is in YYYY-MM-DD format and the date cannot be more than three months in the past, which is the maximum length of history the Telraam API supports.

#### Initial, _eco_counter.tasks.initial_import_counter_data_
Before starting hourly imports, this one-off task must be run, this can be done manually. The task can also be used afterwards, if the hourly importer for some reason gets stuck etc. The task should be configured as a One-off Task. The task requires the counter(s) to be initialized as arguments.
The counters are EC(Eco Counter), TC(Traffic Counter) and LC(Lam Counter). e.g., of arguments ["EC","TC"] would initialize and import the data for
the Eco Counter and the Lam Counter.

#### Force initial, _eco_counter.tasks.force_initial_import_counter_data_
Same as the task above, except for that it discards the check if data is available. 

#### Incremental, _eco_counter.tasks.import_counter_data_
The Interval Schedule should be set every hour for Eco-Counter(EC), Traffic-Counter(TC), Telraam-Counter(TR) and daily for LAM-Counter(LC) as the data gets updated on a daily basis.
![every hour](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/every_hour.PNG)
The counter(s) to be imported must be set as arguments, e.g., ["TC","EC", "LC", "TR"] would import all counters, i.e., Eco Counter, Traffic Counter,
Lam counter and Telraam counter.
### Delete counter data, _eco_counter.tasks.delete_counter_data_
Task can be used to delete specific counter datas. The counter is set as argument, e.g.,["LC"] would delete Lam Counter datas.

### Environment data
Imports AQ (Air Quality) and WO (Weather Observation) history.
Import initial data and station with the task: _environment_data.tasks.initial_import_with_stations_.
To import initial data without deleting/importing the stations run task: _environment_data.tasks.initial_import_.
After the initial import the data should be imported every hour with the incremental task: _environment_data.tasks.incremental_import_.
The importer task takes the data type as **positional argument**, e.g., to import Air Quality data the positional argument is ["AQ"] and for Weather Observations the positional argument is ["WO"]. The incremental tasks should be run every hour.
To delete all the data (also stations) run task: _environment_data.tasks.delete_all_data_.

### Exceptional situations
#### Traffic announcements, _exceptional_situations.tasks.import_traffic_situations_
Imports road works and traffic announcements in Southwest Finland from digitraffic.fi, the importer should be run once a hour.
#### Excavation permits, _exceptional_situations.tasks.import_excavation_permits_
Imports excavation permits in Turku area. The importer task should be run once a day.

#### Delete inactive announcements, _exceptional_situations.tasks.delete_inactive_situations_
The task can be used to delete inactive situations, deletes also the related announcements and locations. Todo, should this task be scheduled in the future?
### Index mobility data Search Columns, _mobility_data.tasks.index_mobility_data_search_columns_
Configure the task as one-off task and run it manually when needed. This task indexes the search columns for mobility data tables and must be run after the mobility data search is taken into use. It can also be used if the search columns needs to be indexed for some reason.The search uses the search columns when searching data, if they are empty or outdated the search results will be faulty, most of the importers updates the search columns automatically.

### Unit maintenance

#### Ski trails, _maintenance.tasks.import_ski_trails_
Before importing ski trail maintenance history the ski trails must be imported. The ski trails must also be imported if there are changes in the source data. The task can be set as a one-off task but is defined to run every 90 days. Running this may clear all of the ski trails off if they are not available anymore.

#### Ski trails maintenance history, _maintenance.tasks.import_ski_trails_maintenance_history_
Imports the maintenance history of ski trails, the importer should be set to run every day to ensure the data keeps updating. The actual trigger for running this task is maintenance/trigger_import with SKI_TRAILS as target. Paikannuspalvelu will send a trigger import ping when the data is updated on their service.

#### Ice tracks maintenance history, maintenance.tasks.import_ice_tracks_maintenance_history
Imports the maintenance history of ice tracks, the import should be set to run every day to ensure the data keeps updating. The actual trigger for running this task is maintenance/trigger_import with ICE_TRACK as target. Paikannuspalvelu will send a trigger import ping when the data is updated on their service.

### Importing all mobility datas.

#### To services list, smbackend_turku.tasks.import_external_sources_
Imports all external sources, i.e., mobility data sources to the services list.
#### To mobility view, _mobility_data.tasks.import_mobility_data_
Imports all mobility data source to the mobility view.

### Culture Routes, _mobility_data.tasks.import_culture_routes_
Schedule the culture routes to be imported once a month. Optionally add argument "--delete" to delete all imported culture routes before importing new ones.
e.g. At 02:00 on day-of-month 3

![once a month](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/once_a_month.PNG)


### Bicycle Stands, _smbackend_turku.tasks.import_bicycle_stands_, source name bicycle_stands
Schedule to be imported once a month.

### Payment Zones, _mobility_data.tasks.import_payments_zones_
Schedule to be imported once a year.

### Gas Filling Stations, _smbackend_turku.tasks.import_gas_filling_stations_, source name gas_filling_stations
Schedule to be imported ~3 times a year.

### Charging stations, _smbackend_turku.tasks.import_charging_stations_
The data should be imported when the data is changed. 

### Scooter restrictions, _mobility_data.tasks.import_scooter_restrictions_
Schedule to be imported once a month.

### Speed limit zones, _mobility_data.tasks.import_speed_limit_zones_
Schedule to be imported twice a year.

### Accessories, _mobility_data.tasks.import_accessories_
Imports benches, public toilets, tables and furniture groups.
Schedule to be imported 4 times a year.

### Bike service stations, _smbackend_turku.tasks.import_bike_service_stations_
The task should be run every time the static data is added or updated. This can also be done from the mobility data DataSource admin view when
adding/updating the data.

### Parking places for car sharing cars, _mobility_data.tasks.import_share_car_parking_places_
The task should be run every time the static data is added or updated. This can also be done from the mobility data DataSource admin view when
adding/updating the data.

### Bicycle networks, _mobility_data.tasks.import_bicycle_networks_
Imports brush salted and brush sanded bicycle networks.
The task should be scheduled to be run 3 times a year.

### Marinas, _mobility_data.tasks.import_marinas_
Imports marinas, guest marina and boat parking. The task should be run once a year(before the boating season) or if the data changes.

### Disabled and no staff parkings, _mobility_data.tasks.import_import_disabled_and_no_staff_parkings_
Imports parking places that are for disabled and not for the staff, as the data is static the importer should be run when the data changes.

### Loading and unloading places, _mobility_data.tasks.import_loading_and_unloading_places_
Imports loading and unloading places. The data is static and therefore the importer should be run when the data changes.

### Lounaistieto shapefiles, _mobility_data.tasks.import_lounaistieto_shapefiles_
The importer should be set to run once a month.
Currently is set to import:
* Marinas in Southwest Finland
* Slipways in Southwest Finland
* Ferry routes in Southwest Finland
* Fishing spots in Southwest Finland
* Common ferry routes(yhteysalusreitti) in Southwest Finland
* Ferry docks in Southwest Finland
* Bus stop Southwest Finland

### Street maintenance history, _maintenance.tasks.import_street_maintenance_history_
All street maintenance history is imported via the same importer. The importer should be run every 15 minutes.
There are four providers:
* Destia
* Infraroad
* Kuntec
* YIT

The arguments are sent to the importer via kwargs as a dictionary(key value pair).
The parameters(keys) are:
* providers(mandatory), **list** of providers to import, e.g., {"providers": ["kuntec"]} or {"providers": ["infraroad", "destia"]}
* history-size, number of days to fetch, e.g., {"providers": ["kuntec"], "history-size": 1}. Note the value is an integer and the max value is 31.
* fetch-size, (only available for Destia and Infraroad), The number of works(point data with a timestamp and a events) to be fetched for every unit. e.g., {"providers": ["destia"], "fetch-size": 1000}. The default value is 10_000 and the value is of type int.

Example of kwargs, imports providers destia and infraroad with history-size 1:
 ![example of kwargs importing destia and infraroad with history-size 1.](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/street_maintenance_kwargs_example.PNG)

Example 2 of kwargs, imports only provider kuntec.:
![Example of kwargs, importing only one provider.](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/street_maintenance_kwargs_example_one_provider.PNG)

**Note**, only the MaintenanceWorks and MaintenanceUnits for the given provider from the latest import are stored and the rest are deleted. The GeometryHistory is generated only if more than one MaintenanceWork is created.


#### Delete street maintenance history, _maintenance.tasks.delete_street_maintenance_history_
This task can be used to delete street maintenance history for a provider. The name of the provider must be given as argument, e.g, ["DESTIA"].

### Paavonpolkus, _mobility_data.tasks.import_paavonpolkus_
The data should be imported if changed, otherwise once a year. 

### Outdoor trails, _mobility_data.tasks.import_outdoor_trails_
Imports paddling, hiking, nature and fitness trails. The importer should be run once a month.
### Traffic signs, _mobility_data.tasks.import_traffic_signs_
Importer should be run once a month.
Imports following signs:
* Crosswalk
* Disabled parking
* Route for disabled 
* Parking terminal
* Ticket machine
* Local traffic bus stop
* Long-distance bus stop
* Parking forbidden
* Obligation to use parking disc
* Paid parking
* Parking lot
* Railway level crossing without booms
* Railway level crossing with booms
* Single track railway level crossing with booms
* taxi stand

### Permits, _mobility_data.tasks.import_permits_
The importer should be run once a week.
Imports following permits:
* ExcavationPermit
* FencePermit
* PlacementPermit

### Outdoor gym devices, _mobility_data.tasks.import_outdoor_gym_devices_
The data is "imported" from the services.units model. The ID of the Unit is stored to the mobile_unit row.
### Föli stops, _mobility_data.tasks.import_foli_stops_
Imports the Föli stops. 
### Föli park and ride stops, _mobility_data.tasks.import_foli_parkandride_stops_
Import the park and ride stops for bikes and cars.

### Outdoor places, _mobility_data.tasks.import_outdoor_places_
Imports:
* Barbecue places
* Lean-tos
The task can be set to be run once a month.

### Parking machines, _mobility_data.tasks.import_parking_machines_
The importer imports from a static GEJSON file, so the importer should be run every time the data changes. The data can be updated by modifying the
DataSource table from the admin. 

### Playgrounds, _mobility_data.tasks.import_playgrounds_
Imports the playgrounds in the city of Turku, the importer can be run once a month.

### Over and underpasses, _mobility_data.tasks.import_under_and_overpasses_
Imports both under and overpasses from Väylävirasto. The importer could be run every month.

### School and kindergarten accessibility areas, _mobility_data.tasks.import_school_and_kindergarten_accessibility_areas_
Imports school and kindergarten accessibility areas. The importer should be run every time the data has changed(yearly?).

### Street area information, _mobility_data.tasks.import_street_area_information_
Imports information (owner, street maintenance class etc..). The importer should be run once a month. 

### Parking garages, _mobility_data.tasks.import_parking_garages_
Importer should be run once a month.

### Voice activated crosswalks, _mobility_data.tasks.import_voice_activated_crosswalks_
As the source data is a static CSV file, the importer should be run when the source data is updated. 

### IoT-Data, _iot.tasks.import_iot_data_
Create a task for every IoT data source. The scheduling depends on how often the source data is updated and what is reasonable to keep the data up to date. Every task needs the three letter name of the IoT data source to be added to the arguments. [See](https://github.com/City-of-Turku/smbackend/wiki/Data-Sources), creating IoT data sources.   

e.g., to add a IoT data source with the three letter name R24. Note the quotes surrounding the name(R24).
![arguments](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/args_example.PNG)

#### These data sources are currently in active use.
Note, the type_name, e.g., R24 must not change, as they are hard coded in the front end.
* R24 (24Rent shared use cars). This is updated every hour.
* CBI (information about city bike stations). This is updated every 30 minutes.
* CBS (statistics of every city bike station). This is updated every 30 minutes.
* FAA (flights that will arrive to Turku Airport). This is updated every hour.
* FAD (flights that will depart from Turku Airport). This is updated every hour.
* SDR (scooters by Ryde). This is updated every 30 minutes.
* SDV (scooters by Voi).
* SDT (scooters by Tier).

## Deleting mobility data, _mobility_data.tasks.delete_mobility_data_
Whit this task it is possible to delete mobility units for given content types. Give content type name as argument e.g., ["PaavonPolku"], would delete all the mobile units that are 'Paavonpolku' content type. It is also possible to give many content types as argument e.g., ["PaavonPolku", "FitnessTrail"].



