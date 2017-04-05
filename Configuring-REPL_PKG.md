# Install 11g

First, log into the database as SYSDBA

    [oracle@lgmnrdemo repl]$ . oraenv
    ORACLE_SID = [se11g] ? se11g
    The Oracle base remains unchanged with value /u01/app/oracle
    [oracle@lgmnrdemo repl]$ sqlplus / as sysdba

    SQL*Plus: Release 11.2.0.4.0 Production on Wed Apr 5 14:16:35 2017

    Copyright (c) 1982, 2013, Oracle.  All rights reserved.


    Connected to:
    Oracle Database 11g Release 11.2.0.4.0 - 64bit Production

    SQL>



Run the **permissions_11g.sql** script.
You will be prompted to supply a username, password and tablespace for the user.

    SQL> @permissions_11g.sql
    Enter value for replication_user: TEST_REPL
    Enter value for password: temp_123
    Enter value for default_replication_tablespace: USERS



Log out of the sys user and log back in as the replication user.

    SQL> exit
    Disconnected from Oracle Database 11g Release 11.2.0.4.0 - 64bit Production
    [oracle@lgmnrdemo repl]$ sqlplus TEST_REPL/temp_123
    
    SQL*Plus: Release 11.2.0.4.0 Production on Wed Apr 5 14:22:07 2017
    
    Copyright (c) 1982, 2013, Oracle.  All rights reserved.
    
    
    Connected to:
    Oracle Database 11g Release 11.2.0.4.0 - 64bit Production

    SQL>


Run the **install.sql** script to install the necessary database objects.

    SQL> @install.sql

# Install 12c
First, log into the database as SYSDBA

    [oracle@lgmnrdemo repl]$ . oraenv
    ORACLE_SID = [se11g] ? corcl
    The Oracle base remains unchanged with value /u01/app/oracle
    [oracle@lgmnrdemo repl]$ sqlplus / as sysdba
    
    SQL*Plus: Release 12.1.0.2.0 Production on Wed Apr 5 14:26:18 2017
    
    Copyright (c) 1982, 2014, Oracle.  All rights reserved.
    
    
    Connected to:
    Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
    With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options
    
    SQL>

Run the **permissions_12c.sql** script.
You will be prompted to supply a username, password and tablespace for the user.
You will be required to create a common user to all PDBs.

    SQL> @permissions_12c.sql
    Enter value for replication_user: C##TEST_REPL
    Enter value for password: temp_123
    Enter value for default_replication_tablespace: USERS

Log out and log back in as the replication user you created.

    SQL> exit
    Disconnected from Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
    With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options
    [oracle@lgmnrdemo repl]$ sqlplus C\#\#TEST_REPL/temp_123
    
    SQL*Plus: Release 12.1.0.2.0 Production on Wed Apr 5 14:29:01 2017
    
    Copyright (c) 1982, 2014, Oracle.  All rights reserved.
    
    
    Connected to:
    Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
    With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options
    
    SQL>


Install the database objects in CDB$ROOT and in every container that you will be replicating changed to and from. 
Here is an example of installing the database objects in CDB$ROOT

    SQL> show con_name
    
    CON_NAME
    ------------------------------
    CDB$ROOT
    SQL> @install
    



Here is an example of installing the objects in a particular PDB

    SQL> alter session set container=PORCL1;
    
    Session altered.
    
    SQL> show con_name
    
    CON_NAME
    ------------------------------
    PORCL1
    SQL> @install.sql

# Initiating a database for DML capture (11g)

Enable minimum level supplemental log data at the database level.
This will require you to connect as SYSDBA or a user with the appropriate privilege.


    [oracle@lgmnrdemo repl]$ sqlplus / as sysdba
    
    SQL*Plus: Release 11.2.0.4.0 Production on Wed Apr 5 14:37:21 2017
    
    Copyright (c) 1982, 2013, Oracle.  All rights reserved.
    
    
    Connected to:
    Oracle Database 11g Release 11.2.0.4.0 - 64bit Production
    
    SQL> alter database add supplemental log data;
    
    Database altered.



Log into the database as the replication user

    [oracle@lgmnrdemo repl]$ . oraenv
    ORACLE_SID = [corcl] ? se11g
    The Oracle base remains unchanged with value /u01/app/oracle
    [oracle@lgmnrdemo repl]$ sqlplus TEST_REPL/temp_123
    
    SQL*Plus: Release 11.2.0.4.0 Production on Wed Apr 5 14:36:16 2017
    
    Copyright (c) 1982, 2013, Oracle.  All rights reserved.
    
    
    Connected to:
    Oracle Database 11g Release 11.2.0.4.0 - 64bit Production
    
    SQL>

Use the **REPL_PKG.INIT_MINING** procedure to configure the database for replication. Because the database is an 11g database without multitenancy, the container name will be left blank and will be defaulted to ‘N/A’

    SQL> set serveroutput on;
    SQL> exec repl_pkg.init_mining();
    Container N/A has been initialized at SCN 2838451
    
    PL/SQL procedure successfully completed.

# Initiating a container for DML capture (12c)
Enable minimum level supplemental log data at the database level.
This will require you to connect as SYSDBA or a user with the appropriate privilege.
In 12c, if you would like to enable minimum supplemental logging on all containers, enable supplemental logging in CDB$ROOT.

    [oracle@lgmnrdemo repl]$ . oraenv
    ORACLE_SID = [se11g] ? corcl
    The Oracle base remains unchanged with value /u01/app/oracle
    [oracle@lgmnrdemo repl]$ sqlplus / as sysdba
    
    SQL*Plus: Release 12.1.0.2.0 Production on Wed Apr 5 14:44:21 2017
    
    Copyright (c) 1982, 2014, Oracle.  All rights reserved.
    
    
    Connected to:
    Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
    With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options
    
    SQL> show con_name
    
    CON_NAME
    ------------------------------
    CDB$ROOT
    
    SQL> alter database add supplemental log data;
    
    Database altered.
    
Alternatively, if you will only be capturing changes from 1 container out of many, you can selectively enable supplemental logging on the container by switching to that container and enabling supplemental logging.

    SQL> alter session set container=PORCL1;
    
    Session altered.
    
    SQL> alter database add supplemental log data;
    
    Database altered.


Use the **REPL_PKG.INIT_MINING** procedure to configure the database for replication. You will need to pass the pluggable database name into the first argument of this procedure.

    SQL> set serveroutput on;
    SQL> exec repl_pkg.init_mining('PORCL1');
    Container PORCL1 has been initialized at SCN 2844344
    
    PL/SQL procedure successfully completed.


# Adding a table to replication tracking (11g)
This should all be done while logged in as the replication user.
The REPL_PKG will only selectively capture DML for tables which you explicitly configure it to monitor. Therefore, you will need to use the **REPL_PKG.ADD_TABLE** procedure to configure REPL_PKG to capture DML. All DML will be stored in the **REPLICATED_TXNS** table. Information on tables being monitored for DML is stored in the **MONITORED_TABLES** table.

Assuming that you have a table **KKEREKOVSKI.HOBBIES** which you want to configure for replication, you can use the following procedure call as the replication user to add the table to the list of monitored tables.

    SQL> set serveroutput on;
    SQL>  exec repl_pkg.add_table('KKEREKOVSKI','HOBBIES');
    Primary Key logging for table KKEREKOVSKI.HOBBIES is now enabled.
    
    PL/SQL procedure successfully completed.




# Adding a table to replication tracking (12c)
This should all be done while logged in as the replication user in the CDB$ROOT container.
The REPL_PKG will only selectively capture DML for tables which you explicitly configure it to monitor. Therefore, you will need to use the **REPL_PKG.ADD_TABLE** procedure to configure REPL_PKG to capture DML. All DML will be stored in the **REPLICATED_TXNS** table. Information on tables being monitored for DML is stored in the **MONITORED_TABLES** table.
Prior to attempting to add a table to the list of monitored tables, you will need to make a private database link that can be used to issue queries in the container. This can be accomplished by using the **create_db_link.sql** script provided with this program. You will be asked for credentials, hostname,port and service_name. 

    SQL> @create_db_link.sql
    Enter value for db_link_name: PORCL1
    Enter value for replication_user: C##TEST_REPL
    Enter value for password: temp_123
    Enter value for host_name: localhost
    Enter value for port_number: 1521
    Enter value for service_name: porcl1.world

The database link can be tested by issuing the following sql which should return the PDB name.

    SQL> select name from v$containers@porcl1.world;

    NAME
    ------------------------------
    PORCL1

Assuming that you have a table **KKEREKOVSKI.HOBBIES** in container **PORCL1** which you want to configure for replication, you can use the following procedure call as the replication user to add the table to the list of monitored tables.

    SQL> set serveroutput on;
    SQL> exec repl_pkg.add_table('KKEREKOVSKI','HOBBIES','PORCL1');
    Primary Key logging for table KKEREKOVSKI.HOBBIES is now enabled in container
    PORCL1.
    
    PL/SQL procedure successfully completed.

# Mining Redo (11g)

DML for all tables in the **MONITORED_TABLES** table can be mined by using the **REPL_PKG.MINE** procedure. In 11g, all arguments should be left as NULL. This procedure will capture all DML for the tables of interest and place the DML into **REPLICATED_TXNS** table. 

    SQL> exec repl_pkg.mine();

# Mining Redo (12c)
DML for all tables in the **MONITORED_TABLES** table for a particular pluggable database can be mined by using the **REPL_PKG.MINE** procedure. In 12c, this procedure must be called from the root container (CDB$ROOT). This procedure will capture all DML for the tables of interest and place the DML into **REPLICATED_TXNS** table in the CDB$ROOT container.

    SQL>  exec repl_pkg.mine('PORCL1');

# Configuring a target database for replication (11g and 12c)

If you are configuring a 12c database to receive changes from a remote database, regardless of the remote version, the below steps need to be done inside the PDB in which the remote DML will be applied.
In order to apply changes to a database you will need a private database link to the source database that is owned by the replication user. This can be accomplished by executing the **create_db_link.sql** script. If you are going to be applying DML captured in a 12c multitenant database, this database link need to connect to the CDB$ROOT container as the common user used for replication in the 12c source database.


    SQL> @create_db_link
    Enter value for db_link_name: CORCL.world
    Enter value for replication_user: c##test_repl
    Enter value for password: temp_123
    Enter value for host_name: localhost
    Enter value for port_number: 1521
    Enter value for service_name: corcl.world

Once you have a database link. You can use the **REPL_PKG.INIT_SYNCING** procedure to configure REPL_PKG to apply DML captured at the remote site.
The procedure takes the following arguments. For a first time setup for receiving changes from a 12c database, you only need to supply the database link name and the container name. If you are receiving changes from an 11g database, you only need to supply the database link name.

    PROCEDURE INIT_SYNCING
     Argument Name                  Type                    In/Out Default?
     ------------------------------ ----------------------- ------ --------
     V_DB_LINK_NAME                 VARCHAR2                IN
     V_CONTAINER_NAME               VARCHAR2                IN     DEFAULT
     N_SYNC_SCN                     NUMBER                  IN     DEFAULT
     B_FORCE                        BOOLEAN                 IN     DEFAULT


    SQL> exec repl_pkg.init_syncing('CORCL.WORLD','PORCL1');
    Container PORCL1@CORCL.WORLD has been initialized at SCN 0
    
    PL/SQL procedure successfully completed.
    

# Applying changes from a remote database (11g and 12c)

The **REPL_PKG.SYNC** procedure can be used to connect to a remote source database and apply any changes stored in the remote **REPLICATED_TXNS** that have not been applied to the target database. **REPL_PKG.SYNC** must be called from the target database and in the case of a 12c target database, the **REPL_PKG.SYNC** procedure must be called from the target container/PDB.

The **REPL_PKG.SYNC** procedure takes 2 arguments. If the source is a 12c database you must specify both the database link pointing to the CDB$ROOT container, and the container/PDB name. In the case of an 11g source database, you only need to supply the database link name.

    PROCEDURE SYNC
     Argument Name                  Type                    In/Out Default?
     ------------------------------ ----------------------- ------ --------
     V_DB_LINK_NAME                 VARCHAR2                IN
     V_CONTAINER_NAME               VARCHAR2                IN     DEFAULT

## 12c Source example
    SQL> exec repl_pkg.sync('CORCL.WORLD','PORCL1');
    
    PL/SQL procedure successfully completed.
    

## 11g Source example
    SQL> exec repl_pkg.sync('SOURCEDB.WORLD');
    
    PL/SQL procedure successfully completed.

