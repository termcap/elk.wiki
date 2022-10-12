* <b>The name of the policy integration had a trailing space.<b>

{"log.level":"error","service.name":"fleet-server","service.name":"fleet-server","fleet.agent.id":"4d731085-7867-445a-a144-b160be4507df","http.request.id":"","fleet.access.apikey.id":"BxxxPydfLKL","ctx":"processPolicy","policyRevision":4,"policyCoordinator":1,"fleet.policy.id":"9c83xxxxxx211c3b","error.message":"fail CreateAPIKey: [400 Bad Request] {\"error\":{\"root_cause\":[{\"type\":\"x_content_parse_exception\",\"reason\":\"[1:107] [role_descriptors] failed to parse field [EDR-windows-10-professional ]\"}],\"type\":\"x_content_parse_exception\",\"reason\":\"[1:107] [api_key_request] failed to parse field [role_descriptors]\",\"caused_by\":{\"type\":\"x_content_parse_exception\",\"reason\":\"[1:107] [role_descriptors] failed to parse field [EDR-windows-10-professional ]\",\"caused_by\":{\"type\":\"validation_exception\",\"reason\":\"Validation Failed: 1: Role names must be at least 1 and no more than 1024 characters. They can contain alphanumeric characters (a-z, A-Z, 0-9), spaces, punctuation, and printable symbols in the Basic Latin (ASCII) block. Leading or trailing whitespace is not allowed.;\"}}},\"status\":400}","@timestamp":"2022-01-25T10:58:32.386Z","message":"fail generate output key"}




* <b>Problem: The message field is not searchable. </b>

<pre>Symptoms could include that the document is not visible in discover as the string being searched is in the message field that has the incorrect field type.
solution: The message field needs to be mapped as message -> other -> match_only_text. Post the change, remember to rollover the index</pre>