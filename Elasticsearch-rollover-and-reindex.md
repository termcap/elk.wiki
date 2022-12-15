* There are times when due to data type conflicts, after fixing the conflicts, it may be required to re-index current data.   
* Follow the below steps and API calls to do this

1. Go to data view, find the conflicts and fix the field mapping conflicts   
2. Rollover the index or data stream with the following API   
```
POST logs-udp.generic-default/_rollover
```
3. Start the re-index 
```
POST _reindex
{
  "source": {
    "index": ".ds-logs-udp.generic-default-2022.11.27-000013"
  },
  "dest": {
    "index": "logs-udp.generic-default",
    "op_type": "create" ## This is required if the destination is a data stream
  }
}
```

* It is possible that the index being re-indexed is very large and the API call will timeout with some kind of ```server error```. This is because the re-index request is still being handled by Elasticsearch and the API has waited too long for the response. In such a scenario, run the following API to see the list of running tasks.   
```
GET _tasks?actions=*reindex&detailed=true
```

* Verify that the reindex task is in progress.  
* To avoid this timeout append ```...?wait_for_completion=false``` to the request, Elasticsearch will create a background task which can then be checked using ```GET .tasks/task/<taskId>``` [source](https://stackoverflow.com/questions/54954538/server-error-while-performing-elasticsearch-reindex-in-place-operation)

* Once the re-indexing is completed, delete the index that was re-indexed to avoid duplicate data with the following API.   
```
DELETE /.ds-logs-udp.generic-default-2022.11.27-000013
```