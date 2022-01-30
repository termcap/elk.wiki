yum install -y yum-utils
yum-config-manager     --add-repo     https://download.docker.com/linux/centos/docker-ce.repo
yum install docker-ce docker-ce-cli containerd.io
systemctl start docker
docker network create elastic
docker pull docker.elastic.co/elasticsearch/elasticsearch:7.16.3
docker run -d --name es01-test --net elastic -p 127.0.0.1:9200:9200 -p 127.0.0.1:9300:9300 \
-e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.16.3
docker pull docker.elastic.co/kibana/kibana:7.16.3
docker run --name kib01-test --net elastic -p 127.0.0.1:5601:5601 \
-e "ELASTICSEARCH_HOSTS=http://es01-test:9200" docker.elastic.co/kibana/kibana:7.16.3
