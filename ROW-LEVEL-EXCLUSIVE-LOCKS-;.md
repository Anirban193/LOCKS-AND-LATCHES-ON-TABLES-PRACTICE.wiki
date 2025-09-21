HOW TO SEE ROW LEVEL LOCKS/EXCLUSIVE LOCKS AND SHARED LOCKS;

TERMINAL 1;

[oracle@vbox ~]$ . oraenv
ORACLE_SID = [cat /etc/oratab] ? prod
The Oracle base has been changed from /home/oracle to /u01/app/oracle
[oracle@vbox ~]$ sqlplus sys/oracle as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Sep 21 12:57:14 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  905969664 bytes
Database Buffers	  620756992 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> create user sha_10 identified by oracle
  2  ;

User created.

SQL> grant create session to sha_10;

Grant succeeded.

SQL> grant select,update,insert on hr.employees to sha_10;

Grant succeeded.

SQL> create user sha_11 identified by oracle;

User created.

SQL> grant create session to sha_11;

Grant succeeded.

SQL> grant select,update,insert on hr.employees to sha_11;

Grant succeeded.

SQL> dsec v$session
SP2-0734: unknown command beginning "dsec v$ses..." - rest of line ignored.
SQL> desc v$session
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 SADDR						    RAW(8)
 SID						    NUMBER
 SERIAL#					    NUMBER
 AUDSID 					    NUMBER
 PADDR						    RAW(8)
 USER#						    NUMBER
 USERNAME					    VARCHAR2(128)
 COMMAND					    NUMBER
 OWNERID					    NUMBER
 TADDR						    VARCHAR2(16)
 LOCKWAIT					    VARCHAR2(16)
 STATUS 					    VARCHAR2(8)
 SERVER 					    VARCHAR2(9)
 SCHEMA#					    NUMBER
 SCHEMANAME					    VARCHAR2(128)
 OSUSER 					    VARCHAR2(128)
 PROCESS					    VARCHAR2(24)
 MACHINE					    VARCHAR2(64)
 PORT						    NUMBER
 TERMINAL					    VARCHAR2(30)
 PROGRAM					    VARCHAR2(48)
 TYPE						    VARCHAR2(10)
 SQL_ADDRESS					    RAW(8)
 SQL_HASH_VALUE 				    NUMBER
 SQL_ID 					    VARCHAR2(13)
 SQL_CHILD_NUMBER				    NUMBER
 SQL_EXEC_START 				    DATE
 SQL_EXEC_ID					    NUMBER
 PREV_SQL_ADDR					    RAW(8)
 PREV_HASH_VALUE				    NUMBER
 PREV_SQL_ID					    VARCHAR2(13)
 PREV_CHILD_NUMBER				    NUMBER
 PREV_EXEC_START				    DATE
 PREV_EXEC_ID					    NUMBER
 PLSQL_ENTRY_OBJECT_ID				    NUMBER
 PLSQL_ENTRY_SUBPROGRAM_ID			    NUMBER
 PLSQL_OBJECT_ID				    NUMBER
 PLSQL_SUBPROGRAM_ID				    NUMBER
 MODULE 					    VARCHAR2(64)
 MODULE_HASH					    NUMBER
 ACTION 					    VARCHAR2(64)
 ACTION_HASH					    NUMBER
 CLIENT_INFO					    VARCHAR2(64)
 FIXED_TABLE_SEQUENCE				    NUMBER
 ROW_WAIT_OBJ#					    NUMBER
 ROW_WAIT_FILE# 				    NUMBER
 ROW_WAIT_BLOCK#				    NUMBER
 ROW_WAIT_ROW#					    NUMBER
 TOP_LEVEL_CALL#				    NUMBER
 LOGON_TIME					    DATE
 LAST_CALL_ET					    NUMBER
 PDML_ENABLED					    VARCHAR2(3)
 FAILOVER_TYPE					    VARCHAR2(13)
 FAILOVER_METHOD				    VARCHAR2(10)
 FAILED_OVER					    VARCHAR2(3)
 RESOURCE_CONSUMER_GROUP			    VARCHAR2(32)
 PDML_STATUS					    VARCHAR2(8)
 PDDL_STATUS					    VARCHAR2(8)
 PQ_STATUS					    VARCHAR2(8)
 CURRENT_QUEUE_DURATION 			    NUMBER
 CLIENT_IDENTIFIER				    VARCHAR2(64)
 BLOCKING_SESSION_STATUS			    VARCHAR2(11)
 BLOCKING_INSTANCE				    NUMBER
 BLOCKING_SESSION				    NUMBER
 FINAL_BLOCKING_SESSION_STATUS			    VARCHAR2(11)
 FINAL_BLOCKING_INSTANCE			    NUMBER
 FINAL_BLOCKING_SESSION 			    NUMBER
 SEQ#						    NUMBER
 EVENT# 					    NUMBER
 EVENT						    VARCHAR2(64)
 P1TEXT 					    VARCHAR2(64)
 P1						    NUMBER
 P1RAW						    RAW(8)
 P2TEXT 					    VARCHAR2(64)
 P2						    NUMBER
 P2RAW						    RAW(8)
 P3TEXT 					    VARCHAR2(64)
 P3						    NUMBER
 P3RAW						    RAW(8)
 WAIT_CLASS_ID					    NUMBER
 WAIT_CLASS#					    NUMBER
 WAIT_CLASS					    VARCHAR2(64)
 WAIT_TIME					    NUMBER
 SECONDS_IN_WAIT				    NUMBER
 STATE						    VARCHAR2(19)
 WAIT_TIME_MICRO				    NUMBER
 TIME_REMAINING_MICRO				    NUMBER
 TIME_SINCE_LAST_WAIT_MICRO			    NUMBER
 SERVICE_NAME					    VARCHAR2(64)
 SQL_TRACE					    VARCHAR2(8)
 SQL_TRACE_WAITS				    VARCHAR2(5)
 SQL_TRACE_BINDS				    VARCHAR2(5)
 SQL_TRACE_PLAN_STATS				    VARCHAR2(10)
 SESSION_EDITION_ID				    NUMBER
 CREATOR_ADDR					    RAW(8)
 CREATOR_SERIAL#				    NUMBER
 ECID						    VARCHAR2(64)
 SQL_TRANSLATION_PROFILE_ID			    NUMBER
 PGA_TUNABLE_MEM				    NUMBER
 SHARD_DDL_STATUS				    VARCHAR2(8)
 CON_ID 					    NUMBER
 EXTERNAL_NAME					    VARCHAR2(1024)
 PLSQL_DEBUGGER_CONNECTED			    VARCHAR2(5)

SQL> select SID,SERIAL# from v$session;

       SID    SERIAL#
---------- ----------
	 1	37741
	 2	23684
	 3	18966
	 4	25554
	 5	56871
	 6	53437
	 7	39536
	 8	20716
	 9	10870
	10	14648
	11	53872

       SID    SERIAL#
---------- ----------
	12	51245
	13	37909
	14	46549
	15	54167
	16	32659
	17	36050
	18	60460
	19	43502
	20	40018
	21	20053
	22	55566

       SID    SERIAL#
---------- ----------
	23	37179
	25	28068
	26	 2674
	28	60493
	29	38133
	30	11162
	31	14238
	32	29801
	34	36595
	35	15221
	38	64563

       SID    SERIAL#
---------- ----------
	39	36162
	40	62684
	41	10420
	43	35627
	44	30026
	45	51661
	47	  628
	50	43590
	52	12848
	55	58125
	66	 8800

       SID    SERIAL#
---------- ----------
	75	14392
	81	 7764
	89	37947
	96	25807
       100	49984
       102	35466
       106	23462
       110	46082
       114	 4681
       120	23958
       122	12031

55 rows selected.

SQL> select SID,SERIAL#,USERNAME from v$session;

       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	 1	37741
SYS

	 2	23684


	 3	18966



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	 4	25554


	 5	56871


	 6	53437



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	 7	39536


	 8	20716


	 9	10870



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	10	14648


	11	53872


	12	51245
SYS


       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	13	37909


	14	46549


	15	54167



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	16	32659


	17	36050


	18	60460



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	19	43502


	20	40018


	21	20053



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	22	55566


	23	37179


	25	28068



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	26	 2674


	28	60493


	29	38133



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	30	11162


	31	14238


	32	29801



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	34	36595


	35	15221


	38	64563



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	39	36162


	40	62684


	41	10420



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	43	35627


	44	30026


	45	51661



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	47	  628


	50	43590


	52	12848



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	55	58125


	66	 8800
SHA_11

	75	14392



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
	81	 7764


	89	37947


	96	25807



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
       100	49984


       102	35466


       106	23462



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
       110	46082


       114	 4681
SHA_10

       120	23958



       SID    SERIAL#
---------- ----------
USERNAME
--------------------------------------------------------------------------------
       122	12031



55 rows selected.

SQL> col username for a20
SQL> /

       SID    SERIAL# USERNAME
---------- ---------- --------------------
	 1	37741 SYS
	 2	23684
	 3	18966
	 4	25554
	 5	56871
	 6	53437
	 7	39536
	 8	20716
	 9	10870
	10	14648
	11	53872

       SID    SERIAL# USERNAME
---------- ---------- --------------------
	12	51245 SYS
	13	37909
	14	46549
	15	54167
	16	32659
	17	36050
	18	60460
	19	43502
	20	40018
	21	20053
	22	55566

       SID    SERIAL# USERNAME
---------- ---------- --------------------
	23	37179
	25	28068
	26	 2674
	28	60493
	29	38133
	30	11162
	31	14238
	32	29801
	34	36595
	35	15221
	38	64563

       SID    SERIAL# USERNAME
---------- ---------- --------------------
	39	36162
	40	62684
	41	10420
	43	35627
	44	30026
	45	51661
	47	  628
	50	43590
	52	12848
	55	58125
	66	 8800 SHA_11

       SID    SERIAL# USERNAME
---------- ---------- --------------------
	75	14392
	81	 7764
	89	37947
	96	25807
       100	49984
       102	35466
       106	23462
       110	46082
       114	 4681 SHA_10
       120	23958
       122	12031

55 rows selected.

SQL> select sid,serial#,username from v$session where username='SHA_10';

       SID    SERIAL# USERNAME
---------- ---------- --------------------
       114	 4681 SHA_10

SQL> select sid,serial#,username from v$session where username='SHA_11';

       SID    SERIAL# USERNAME
---------- ---------- --------------------
	66	 8800 SHA_11

SQL> 

TERMINAL 2 ;

USER SHA_10 LOGS IN

[oracle@vbox ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox ~]$ sqlplus sha_10/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Sep 21 13:00:26 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show user
USER is "SHA_10"
SQL> set line 200 pages 200

SQL> desc hr.employees    
 Name											   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPLOYEE_ID										   NOT NULL NUMBER(6)
 FIRST_NAME										    VARCHAR2(20)
 LAST_NAME										   NOT NULL VARCHAR2(25)
 EMAIL											   NOT NULL VARCHAR2(25)
 PHONE_NUMBER										    VARCHAR2(20)
 HIRE_DATE										   NOT NULL DATE
 JOB_ID 										   NOT NULL VARCHAR2(10)
 SALARY 										    NUMBER(8,2)
 COMMISSION_PCT 									    NUMBER(2,2)
 MANAGER_ID										    NUMBER(6)
 DEPARTMENT_ID										    NUMBER(4)

SQL> set line 200 pages 200
SQL> select EMPLOYEE_ID,FIRST_NAME, LAST_NAME,SALARY,DEPARTMENT_ID from hr.employees;

EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY DEPARTMENT_ID
----------- -------------------- ------------------------- ---------- -------------
	100 Steven		 King				24000		 90
	101 Neena		 Kochhar			17000		 90
	102 Lex 		 De Haan			17000		 90
	103 Alexander		 Hunold 			 9000		 60
	104 Bruce		 Ernst				 6000		 60
	105 David		 Austin 			 4800		 60
	106 Valli		 Pataballa			 4800		 60
	107 Diana		 Lorentz			 4200		 60
	108 Nancy		 Greenberg			12008		100
	109 Daniel		 Faviet 			 9000		100
	110 John		 Chen				 8200		100
	111 Ismael		 Sciarra			 7700		100
	112 Jose Manuel 	 Urman				 7800		100
	113 Luis		 Popp				 6900		100
	114 Den 		 Raphaely			11000		 30
	115 Alexander		 Khoo				 3100		 30
	116 Shelli		 Baida				 2900		 30
	117 Sigal		 Tobias 			 2800		 30
	118 Guy 		 Himuro 			 2600		 30
	119 Karen		 Colmenares			 2500		 30
	120 Matthew		 Weiss				 8000		 50
	121 Adam		 Fripp				 8200		 50
	122 Payam		 Kaufling			 7900		 50
	123 Shanta		 Vollman			 6500		 50
	124 Kevin		 Mourgos			 5800		 50
	125 Julia		 Nayer				 3200		 50
	126 Irene		 Mikkilineni			 2700		 50
	127 James		 Landry 			 2400		 50
	128 Steven		 Markle 			 2200		 50
	129 Laura		 Bissot 			 3300		 50
	130 Mozhe		 Atkinson			 2800		 50
	131 James		 Marlow 			 2500		 50
	132 TJ			 Olson				 2100		 50
	133 Jason		 Mallin 			 3300		 50
	134 Michael		 Rogers 			 2900		 50
	135 Ki			 Gee				 2400		 50
	136 Hazel		 Philtanker			 2200		 50
	137 Renske		 Ladwig 			 3600		 50
	138 Stephen		 Stiles 			 3200		 50
	139 John		 Seo				 2700		 50
	140 Joshua		 Patel				 2500		 50
	141 Trenna		 Rajs				 3500		 50
	142 Curtis		 Davies 			 3100		 50
	143 Randall		 Matos				 2600		 50
	144 Peter		 Vargas 			 2500		 50
	145 John		 Russell			14000		 80
	146 Karen		 Partners			13500		 80
	147 Alberto		 Errazuriz			12000		 80
	148 Gerald		 Cambrault			11000		 80
	149 Eleni		 Zlotkey			10500		 80
	150 Peter		 Tucker 			10000		 80
	151 David		 Bernstein			 9500		 80
	152 Peter		 Hall				 9000		 80
	153 Christopher 	 Olsen				 8000		 80
	154 Nanette		 Cambrault			 7500		 80
	155 Oliver		 Tuvault			 7000		 80
	156 Janette		 King				10000		 80
	157 Patrick		 Sully				 9500		 80
	158 Allan		 McEwen 			 9000		 80
	159 Lindsey		 Smith				 8000		 80
	160 Louise		 Doran				 7500		 80
	161 Sarath		 Sewall 			 7000		 80
	162 Clara		 Vishney			10500		 80
	163 Danielle		 Greene 			 9500		 80
	164 Mattea		 Marvins			 7200		 80
	165 David		 Lee				 6800		 80
	166 Sundar		 Ande				 6400		 80
	167 Amit		 Banda				 6200		 80
	168 Lisa		 Ozer				11500		 80
	169 Harrison		 Bloom				10000		 80
	170 Tayler		 Fox				 9600		 80
	171 William		 Smith				 7400		 80
	172 Elizabeth		 Bates				 7300		 80
	173 Sundita		 Kumar				 6100		 80
	174 Ellen		 Abel				11000		 80
	175 Alyssa		 Hutton 			 8800		 80
	176 Jonathon		 Taylor 			 8600		 80
	177 Jack		 Livingston			 8400		 80
	178 Kimberely		 Grant				 7000
	179 Charles		 Johnson			 6200		 80
	180 Winston		 Taylor 			 3200		 50
	181 Jean		 Fleaur 			 3100		 50
	182 Martha		 Sullivan			 2500		 50
	183 Girard		 Geoni				 2800		 50
	184 Nandita		 Sarchand			 4200		 50
	185 Alexis		 Bull				 4100		 50
	186 Julia		 Dellinger			 3400		 50
	187 Anthony		 Cabrio 			 3000		 50
	188 Kelly		 Chung				 3800		 50
	189 Jennifer		 Dilly				 3600		 50
	190 Timothy		 Gates				 2900		 50
	191 Randall		 Perkins			 2500		 50
	192 Sarah		 Bell				 4000		 50
	193 Britney		 Everett			 3900		 50
	194 Samuel		 McCain 			 3200		 50
	195 Vance		 Jones				 2800		 50
	196 Alana		 Walsh				 3100		 50
	197 Kevin		 Feeney 			 3000		 50
	198 Donald		 OConnell			 2600		 50
	199 Douglas		 Grant				 2600		 50
	200 Jennifer		 Whalen 			 4400		 10
	201 Michael		 Hartstein			13000		 20
	202 Pat 		 Fay				 6000		 20
	203 Susan		 Mavris 			 6500		 40
	204 Hermann		 Baer				10000		 70
	205 Shelley		 Higgins			12008		110
	206 William		 Gietz				 8300		110

107 rows selected.

SQL> update hr.employees set first_name='STEPHEN' where employee_id=100;

1 row updated.

SQL> NO COMMIT/ROLLBACK STATEMENT FIRED.

TERMINAL 3;

USER SHA_11 LOGS IN

[oracle@vbox ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox ~]$ sqlplus sha_11/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Sep 21 13:06:11 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show user
USER is "SHA_11"
SQL> set line 200 pages 200 
SQL> select EMPLOYEE_ID,FIRST_NAME, LAST_NAME,SALARY,DEPARTMENT_ID from hr.employees;

EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY DEPARTMENT_ID
----------- -------------------- ------------------------- ---------- -------------
	100 Steven		 King				24000		 90
	101 Neena		 Kochhar			17000		 90
	102 Lex 		 De Haan			17000		 90
	103 Alexander		 Hunold 			 9000		 60
	104 Bruce		 Ernst				 6000		 60
	105 David		 Austin 			 4800		 60
	106 Valli		 Pataballa			 4800		 60
	107 Diana		 Lorentz			 4200		 60
	108 Nancy		 Greenberg			12008		100
	109 Daniel		 Faviet 			 9000		100
	110 John		 Chen				 8200		100
	111 Ismael		 Sciarra			 7700		100
	112 Jose Manuel 	 Urman				 7800		100
	113 Luis		 Popp				 6900		100
	114 Den 		 Raphaely			11000		 30
	115 Alexander		 Khoo				 3100		 30
	116 Shelli		 Baida				 2900		 30
	117 Sigal		 Tobias 			 2800		 30
	118 Guy 		 Himuro 			 2600		 30
	119 Karen		 Colmenares			 2500		 30
	120 Matthew		 Weiss				 8000		 50
	121 Adam		 Fripp				 8200		 50
	122 Payam		 Kaufling			 7900		 50
	123 Shanta		 Vollman			 6500		 50
	124 Kevin		 Mourgos			 5800		 50
	125 Julia		 Nayer				 3200		 50
	126 Irene		 Mikkilineni			 2700		 50
	127 James		 Landry 			 2400		 50
	128 Steven		 Markle 			 2200		 50
	129 Laura		 Bissot 			 3300		 50
	130 Mozhe		 Atkinson			 2800		 50
	131 James		 Marlow 			 2500		 50
	132 TJ			 Olson				 2100		 50
	133 Jason		 Mallin 			 3300		 50
	134 Michael		 Rogers 			 2900		 50
	135 Ki			 Gee				 2400		 50
	136 Hazel		 Philtanker			 2200		 50
	137 Renske		 Ladwig 			 3600		 50
	138 Stephen		 Stiles 			 3200		 50
	139 John		 Seo				 2700		 50
	140 Joshua		 Patel				 2500		 50
	141 Trenna		 Rajs				 3500		 50
	142 Curtis		 Davies 			 3100		 50
	143 Randall		 Matos				 2600		 50
	144 Peter		 Vargas 			 2500		 50
	145 John		 Russell			14000		 80
	146 Karen		 Partners			13500		 80
	147 Alberto		 Errazuriz			12000		 80
	148 Gerald		 Cambrault			11000		 80
	149 Eleni		 Zlotkey			10500		 80
	150 Peter		 Tucker 			10000		 80
	151 David		 Bernstein			 9500		 80
	152 Peter		 Hall				 9000		 80
	153 Christopher 	 Olsen				 8000		 80
	154 Nanette		 Cambrault			 7500		 80
	155 Oliver		 Tuvault			 7000		 80
	156 Janette		 King				10000		 80
	157 Patrick		 Sully				 9500		 80
	158 Allan		 McEwen 			 9000		 80
	159 Lindsey		 Smith				 8000		 80
	160 Louise		 Doran				 7500		 80
	161 Sarath		 Sewall 			 7000		 80
	162 Clara		 Vishney			10500		 80
	163 Danielle		 Greene 			 9500		 80
	164 Mattea		 Marvins			 7200		 80
	165 David		 Lee				 6800		 80
	166 Sundar		 Ande				 6400		 80
	167 Amit		 Banda				 6200		 80
	168 Lisa		 Ozer				11500		 80
	169 Harrison		 Bloom				10000		 80
	170 Tayler		 Fox				 9600		 80
	171 William		 Smith				 7400		 80
	172 Elizabeth		 Bates				 7300		 80
	173 Sundita		 Kumar				 6100		 80
	174 Ellen		 Abel				11000		 80
	175 Alyssa		 Hutton 			 8800		 80
	176 Jonathon		 Taylor 			 8600		 80
	177 Jack		 Livingston			 8400		 80
	178 Kimberely		 Grant				 7000
	179 Charles		 Johnson			 6200		 80
	180 Winston		 Taylor 			 3200		 50
	181 Jean		 Fleaur 			 3100		 50
	182 Martha		 Sullivan			 2500		 50
	183 Girard		 Geoni				 2800		 50
	184 Nandita		 Sarchand			 4200		 50
	185 Alexis		 Bull				 4100		 50
	186 Julia		 Dellinger			 3400		 50
	187 Anthony		 Cabrio 			 3000		 50
	188 Kelly		 Chung				 3800		 50
	189 Jennifer		 Dilly				 3600		 50
	190 Timothy		 Gates				 2900		 50
	191 Randall		 Perkins			 2500		 50
	192 Sarah		 Bell				 4000		 50
	193 Britney		 Everett			 3900		 50
	194 Samuel		 McCain 			 3200		 50
	195 Vance		 Jones				 2800		 50
	196 Alana		 Walsh				 3100		 50
	197 Kevin		 Feeney 			 3000		 50
	198 Donald		 OConnell			 2600		 50
	199 Douglas		 Grant				 2600		 50
	200 Jennifer		 Whalen 			 4400		 10
	201 Michael		 Hartstein			13000		 20
	202 Pat 		 Fay				 6000		 20
	203 Susan		 Mavris 			 6500		 40
	204 Hermann		 Baer				10000		 70
	205 Shelley		 Higgins			12008		110
	206 William		 Gietz				 8300		110

107 rows selected.

SQL> update hr.employees set salary=25000 where employee_id=100;

USER SHA_11 TRYING TO UPDATE SALARY ON THE SAME ROW WHERE EMP_ID=100 BUT HAS TO WAIT SINCE USER SHA_10 HASNT FIRED COMMIT/ROLLBACK COMMAND.

A ROW LEVEL LOCK/EXCLUSIVE LOCK HAS APPEARED ON THE SAME ROW ALONG WITH A SHARED LOCK ON THE ENTIRE HR.EMPLOYEES TABLE.

