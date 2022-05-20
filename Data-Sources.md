# About
DataSource instances are the source data for importers that uses static data files.
![Choose DataSource](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/choose_data_source.PNG)


# Adding
![Add data source](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/add_data_source.PNG)
1. Give a descriptive _name_
2. Choose the _type name_, **Note** there can only be one instance with the same _type name_. The _type name_ is also the name of the importer.
3. Choose the file, be extra careful that the data in the file is supported by the _type name_/importer. 
4. Select if the importer should be run when the instance is saved, by default the importer will be run. **Note** after the instance is saved, wait
until the importer has finished, this might take minutes. If the page is closed, realoaded etc. the instance will **not** be saved.
The importer run can be monitored from the browser, i.e. in chrome:
Importer is being run, wait:

![Chrome loading](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/chrome_loading.PNG)

Importer has finished:

![Chrome finished](https://github.com/City-of-Turku/smbackend/blob/develop/wiki_images/chrome_finished.PNG)





