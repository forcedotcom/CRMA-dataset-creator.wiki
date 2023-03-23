# Loading Data to CRMA as dataset

The dataset-creator utility  loads data to CRMA via  the External Data API with the Salesforce REST API to  transport the data into the CRMA interface objects:  InsightsExternalData (Header) and InsightsExternalDataPart (Data Part) . A high-level architecture for the External Data API is provided below showing the dataset-creator approach. Note that the all the data is loaded to the API objects before the indexer is kicked off to create the CRMA dataset (commonly denoted  by a hexagon), the dataset is not directly updated. Several connectors of various ETL vendors, as well as the DatasetUtils, use the External Data API objects to upload the data from their ETL integration jobs but in general use the salesforce SOAP or Bulk API v1.0 to transport the data .
![EA Data Loader - Plan ](https://user-images.githubusercontent.com/57155781/177154219-fbfe670d-5994-43d9-81b0-576ceac6c371.jpg)


*The InsightsExternalData and InsightsExternalDataPart Objects    *

The InsightsExternalData object is used as a control object to configure the metadata for the dataset such as its name, the data format (CSV) ,  the metadata schema json, the update operation (Append, Upsert, Overwrite), as well as control the update action triggering the workflow to create the dataset. The initial process is to insert a row to return the InsightsExternalData row ID (parent ID) that is then used by the InsightsExternalDataPart object to maintain the relationship. The InsightsExternalDataPart object holds the actual data which is loaded into one or more rows in 10 megabytes (Mb) chunks as per EDI documentation however in this implementation to support scale and robustness the chunk size has been increased to 32Mb in line with standard Salesforce REST blob field limits, with the parent ID and part number so that the data can be reconstituted into a single dataset.

![Copy of Campfire Loading Data into EA (1)](https://user-images.githubusercontent.com/57155781/177154589-563bc4be-47bb-4f8d-aa07-ce7c84e59355.png)


The External Data API objects are described more fully here:[External Data API Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.238.0.bi_dev_guide_ext_data.meta/bi_dev_guide_ext_data/bi_ext_data_overview.htm). The data format for the CSV file can be found here: [External Data API Format Guide](https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/bi_dev_guide_ext_data_format.pdf)

*Approaches to load data into the External Data API Objects*

Salesforce provides several approaches to load the data into Salesforce objects. In this implementation with use oauth and REST to load data into the CRMA External Data API. The REST API allows you to perform CRUD actions on Salesforce objects. It provides authentication service and interoperability between platforms.

The dataset creator is a simple lean and performant utility to load data to the CRMA. It has been deliberately designed without 3rd party jars so that it can pass any stringent security requirements. It is multithreaded and the datapart has been set at 32Mb as being optimal for no of calls and scale beyond the 40Gb single file size limit should it be increased. This utility has been tested at 36Gb gziped file of 236Gb csv file.


The general steps for dataset-creator are :

1. Prepare your data in a CSV format. Create a metadata json schema file to describe the structure of the data. One way to do confirm that  that the data is in a correct format is to load a sample of it via the CRAM Create dataset UI and download the meta schema file. You can then amend that meta file manually as you see fit for example to define a field as Multivalue.
2. Create a connected app see [help](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/intro_oauth_and_connected_apps.htm) and use the consumer key and consumer id for oauth authentication.
3. Initially prepare and configure the upload by inserting a row into the InsightsExternalData with the name of the dataset, the metadata schema json,  the data format and the update operation. This returns a parent ID to pass to the InsightsExternalDataParts.
4. The CSV data is either compressed, or if already in gzip used as is, and then  split into 32Mb parts if the data file is greater than 32Mb. 
5. The data files are identified by their part number and file name and added to a blocking queue by a producer thread. There are three data part  loader threads that consume the queue. The  parts are loaded into the InsightsExternalDataParts object maintaining their sequence and relationship to the parent ID.
6. The workflow to create the dataset by updating the action on the InsightsExternalData object to ‘process’.
7. There is no monitoring of the eventual success of the dataset creation. There is code for the App Id retrieval in the utility which provide an example of  querying  a salesforce object by a REST call if you wish to add that.
