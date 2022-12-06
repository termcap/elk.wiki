* List index mappings for an index 
<br>GET logs-udp.generic-default/_mapping/field/smtp.id <- specific fields
<br>GET logs-udp.generic-default/_mapping <- all fields

* List if a field exists in a index pattern and what are its mapping types ? 
<br>GET logs-\*/_field_caps?fields=process.name
<br>GET logs-\*/_field_caps?fields=process.pid

* Delete events from elastic
<br>DELETE /.ds-logs-system.security-default-2022.12.05-000003/_doc/16Gp5oQBx9BH7qG_qSiH