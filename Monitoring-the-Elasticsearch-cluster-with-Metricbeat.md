monitor the Elasticsearch cluster with Metricbeat

es1 - elasticsearch node

yum install metricbeat

metricbeat.yml

modules/elasticsearch-xpack.yml

metricbeat test config
metricbeat module enable elasticsearch-xpack