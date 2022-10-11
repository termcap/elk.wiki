* List index mappings for an index 
<br>GET logs-udp.generic-default/_mapping/field/smtp.id <- specific fields
<br>GET logs-udp.generic-default/_mapping <- all fields

* List if a field exists in a index pattern and what are its mapping types ? 
<br>GET logs-\*/_field_caps?fields=process.name
<br>GET logs-\*/_field_caps?fields=process.pid