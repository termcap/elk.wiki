## Log the process making network connection
-a always,exit -F arch=x86_64 -S connect -F key=connect

## Log the process with its arguments
-a always,exit -F arch=x86_64 -S execve -F key=EXEC-ARGS
