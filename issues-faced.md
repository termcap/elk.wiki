1 - Ingest pipeline for custom logs would not work due to the incorrect data set name, which led to the wrong index template applied which caused no pipeline to run. fixed it by changing the same of the data set to the correct one after extensively studying the format of data streams

2 - field mapping conflicts fixed them by correcting the field types

3 - re-index won't work as expected, re-index API for data streams is slightly different it requires the data stream name as the destination and op as create