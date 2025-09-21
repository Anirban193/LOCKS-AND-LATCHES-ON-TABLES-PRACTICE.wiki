TERMINAL 1 

SHOW USER 

USER IS "SYS"

SQL> grant create table to sha_10;

Grant succeeded.

SQL> grant create table to sha_11;

Grant succeeded.

TERMINAL 3;

SHOW USER

USER IS "SHA 11"

107 rows selected.

SQL> update hr.employees set salary=25000 where employee_id=100;

1 row updated.

THE SAME ROW HAS BEEN UPDATED AFTER USER SHA_10 HAS FIRED COMMIT STATEMENT FROM TERMINAL 2 BUT STILL THE SHARED LOCK IS THERE SINCE USER SHA_11 HASNT
FIRED COMMIT STATEMENT FROM TERMINAL 3 AFTER HIS UPDATE QUERY GOT EXECUTED.

HENCE WHEN USER SHA_10 TRIES TO MODIFY THE FIRST_NAME COLUMN FROJM HR.EMPLOYEES TABLE AFTER FIRING THE REQUIRED STATEMENT THE RESULT COMES AS

SQL> alter table hr.employees modify first_name varchar2(30);
alter table hr.employees modify first_name varchar2(30)
               *
ERROR at line 1:
ORA-00054: resource busy and acquire with NOWAIT specified or timeout expired





 


