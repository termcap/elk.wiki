* List index mappings for an index   
```
GET logs-udp.generic-default/_mapping/field/smtp.id <- specific fields   
GET logs-udp.generic-default/_mapping <- all fields   
```

* List if a field exists in a index pattern and what are its mapping types ? 
```
GET logs-\*/_field_caps?fields=process.name   
GET logs-\*/_field_caps?fields=process.pid   
```

* Delete events from elastic   
```
DELETE /.ds-logs-system.security-default-2022.12.05-000003/_doc/16Gp5oQBx9BH7qG_qSiH   
```

* Query for file hash field within an index. Ref: [StackOverflow](https://stackoverflow.com/questions/54535171/elasticsearch-query-on-indexes-whose-name-is-matching-a-certain-pattern)   

```
GET /.ds-logs-windows.sysmon_operational-default-*/_search 
{  
  "query": {
    "match": {      
      "file.hash.md5": "b5a9e66d74744b0a2c9116ab3850bff2"
     }  
   }
}
```

* Query for file hash field within an index pattern.

```
GET logs-*/_search 
{
  "query": {
    "match": {
      "file.hash.md5": "b5a9e66d74744b0a2c9116ab3850bff2"
    }
  }
}
```
* Important API parameters for Elasticsearch Python Client. [Elasticsearch Python Client API Reference ](https://elasticsearch-py.readthedocs.io/en/v8.5.3/api.html#module-elasticsearch)   
```
size=0 # Do not return search results, just inform on the matches. 
terminate_after=1 # Terminate query execution whenever the first matching document was found
track_total_hits=false | true # Get the exact count, not the default 10,000
```


