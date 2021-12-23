* monitor the Elasticsearch cluster with Metricbeat

* es1 - elasticsearch node


1. Add the xpack.monitoring.collection.enabled: true to elasticsearch.yml
2. yum install metricbeat
3. metricbeat module enable elasticsearch-xpack
3. [metricbeat.yml](https://github.com/termcap/elk/blob/main/metricbeat.yml)
4. [modules/elasticsearch-xpack.yml](https://github.com/termcap/elk/blob/main/elasticsearch-xpack.yml)
5. metricbeat test config
6. metricbeat setup -e
7. systemctl metricbeat start
8. systemctl enable metricbeat 
