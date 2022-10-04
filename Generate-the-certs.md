* Generate the CA

./elasticsearch-certutil ca --pem --out /opt/certs/elk-ca.zip

* setup the siem-certs.yml file and then generate the rest of the certifcates

/usr/share/elasticsearch/bin/elasticsearch-certutil cert --silent --pem --ca-cert /opt/certs/ca/ca.crt --ca-key /opt/certs/ca/ca.key --in /opt/certs/siem-certs.yml --out /opt/certs/siem-certs.zip