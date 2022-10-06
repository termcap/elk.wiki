Exclude some process from being logged: 
https://linux-audit.redhat.narkive.com/K1hn1ZZp/excluding-few-executable-from-audit-rules-in-redhat6-5
https://access.redhat.com/solutions/2482361

check and load rules: augenrules --check then augenrules --load

list currently running audit rules: auditctl -l

Query audit data with ausearch https://www.tecmint.com/query-audit-logs-using-ausearch-tool-on-centos-rhel/

Live logs for audit.log: tail -f /var/log/audit/audit.log | ausearch -i

Delete all rules from memory (all rules will reload on reboot): auditctl -D

