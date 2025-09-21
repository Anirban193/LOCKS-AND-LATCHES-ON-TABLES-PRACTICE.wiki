TERMINAL 3

SHOW USER 

USER IS "SHA_11"

SQL> update hr.employees set salary=25000 where employee_id=100;

1 row updated.

SQL> commit;

Commit complete.

USER SHA_11 HAS NOW COMMITED 

HENCE SHARED LOCK HAS AUTOMATICALLY DISAPPEARED FROM THE ENTIRE LEVEL

TERMINAL 4

SHOW USER 

USER IS "HR"

[oracle@vbox ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox ~]$ sqlpus hr/oracle
bash: sqlpus: command not found...
[oracle@vbox ~]$ sqlplus hr/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Sep 21 13:59:14 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Thu Sep 18 2025 19:08:29 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> alter table hr.employees modify first_name varchar2(30);

Table altered.

SQL> 


