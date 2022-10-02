1. unistall the fleet server and the agent with the ./elastic-agent uninstall command
2. stop the elastic-agent server and disable it via systemctl
3. reboot
4. Enroll the agent as normal, do not use the enrolment token for --fleet-server-service-token can be found in fleet.yml in the old fleet server /opt/Elastic/Agent/fleet.yml as the item service_token
5. To find out the policy id go to fleet -> agent policies -> three dots -> view policy

2022-10-02T07:09:17.544Z        INFO    log/reporter.go:40      2022-10-02T07:09:17Z - message: Application: [19961215-af90-40ac-bc5b-7c7ceb73777d]: State changed to UPDATING: Update to version '7.17.0' started - type: 'STATE' - sub_type: 'UPDATING'
2022-10-02T07:09:17.546Z        WARN    [transport]     transport/tcp.go:52     DNS lookup failure "artifacts.elastic.co": lookup artifacts.elastic.co on [::1]:53: read udp [::1]:54289->[::1]:53: read: connection refused
2022-10-02T07:09:18.590Z        ERROR   log/reporter.go:36      2022-10-02T07:09:18Z - message: Application: [19961215-af90-40ac-bc5b-7c7ceb73777d]: State changed to FAILED: failed upgrade of agent binary: 2 errors occurred:

1664698965.786      0 10.5.7.122 TAG_NONE/400 4390 NONE error:invalid-request - HIER_NONE/- text/html
