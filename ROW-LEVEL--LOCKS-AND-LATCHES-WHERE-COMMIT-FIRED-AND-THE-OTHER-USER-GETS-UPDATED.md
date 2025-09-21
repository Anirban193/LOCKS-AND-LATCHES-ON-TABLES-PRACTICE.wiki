TERMINAL 2 

SHOW USER 

USER IS SHA_10


SQL> update hr.employees set first_name='STEPHEN' where employee_id=100;

1 row updated.

SQL> commit
  2  ;

Commit complete.

SQL> 

TERMINAL 3;

SHOW USER 

USER IS SHA_11;


SQL> update hr.employees set salary=25000 where employee_id=100;

1 row updated.

SQL> 

