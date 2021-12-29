1. unistall the fleet server and the agent with the ./elastic-agent uninstall command
2. stop the elastic-agent server and disable it via systemctl
3. reboot
4. Enroll the agent as normal, do not use the enrolment token for --fleet-server-service-token can be found in fleet.yml in the old fleet server /opt/Elastic/Agent/fleet.yml as the item service_token
5. To find out the policy id go to fleet -> agent policies -> three dots -> view policy