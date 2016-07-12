## Overview
Generally you will want to synchronise data from a SQL Server data source on a remote server.
To access the remote data source, you need to create a linked server on the target server, pointing to the source server.

You will need to also create a linked server login for the linked server.
The login should have privileges to read the schema and data on the source database.

## Examples
These examples show the creation of the linked server and options that have been tested.
The creation of logins is not shown in the examples because this can be done a number of ways and is not critical to the operation of SQL Sync Hub.

### Example with Linked Server Name same as SQL Server Name
This is the type of linked server created when you choose a _Sql Server_ server type from the Management studio GUI.

    EXEC master.dbo.sp_addlinkedserver @server = N'MYTESTSERVER', @srvproduct=N'SQL Server';
    
    GO
    
    EXEC master.dbo.sp_serveroption @server=N'MYTESTSERVER', @optname=N'data access', @optvalue=N'true'
    EXEC master.dbo.sp_serveroption @server=N'MYTESTSERVER', @optname=N'rpc', @optvalue=N'true'
    EXEC master.dbo.sp_serveroption @server=N'MYTESTSERVER', @optname=N'rpc out', @optvalue=N'true'
    EXEC master.dbo.sp_serveroption @server=N'MYTESTSERVER', @optname=N'collation compatible', @optvalue=N'false'
    EXEC master.dbo.sp_serveroption @server=N'MYTESTSERVER', @optname=N'use remote collation', @optvalue=N'false'
    EXEC master.dbo.sp_serveroption @server=N'MYTESTSERVER', @optname=N'connect timeout', @optvalue=N'0'
    EXEC master.dbo.sp_serveroption @server=N'MYTESTSERVER', @optname=N'query timeout', @optvalue=N'0'
    EXEC master.dbo.sp_serveroption @server=N'MYTESTSERVER', @optname=N'collation name', @optvalue=null
    EXEC master.dbo.sp_serveroption @server=N'MYTESTSERVER', @optname=N'lazy schema validation', @optvalue=N'false'
    EXEC master.dbo.sp_serveroption @server=N'MYTESTSERVER', @optname=N'remote proc transaction promotion', @optvalue=N'true'

### Example with Linked Server Name different from SQL Server Name
This example shows how to set up a linked server to a SQL Server database where the linked server has a different name to the SQL Server. This can be used for named instances or for servers with custom connection strings.

    EXEC master.dbo.sp_addlinkedserver
               @server = N'TESTLINKEDSERVER',
               @srvproduct = N'MSSQL',
               @provider = N'SQLNCLI',
               @provstr = N'PROVIDER=SQLOLEDB;SERVER=MyTestServer';
    
    GO
    
    EXEC master.dbo.sp_serveroption @server=N'TESTLINKEDSERVER', @optname=N'data access', @optvalue=N'true'
    EXEC master.dbo.sp_serveroption @server=N'TESTLINKEDSERVER', @optname=N'rpc', @optvalue=N'true'
    EXEC master.dbo.sp_serveroption @server=N'TESTLINKEDSERVER', @optname=N'rpc out', @optvalue=N'true'
    EXEC master.dbo.sp_serveroption @server=N'TESTLINKEDSERVER', @optname=N'collation compatible', @optvalue=N'false'
    EXEC master.dbo.sp_serveroption @server=N'TESTLINKEDSERVER', @optname=N'use remote collation', @optvalue=N'false'
    EXEC master.dbo.sp_serveroption @server=N'TESTLINKEDSERVER', @optname=N'connect timeout', @optvalue=N'0'
    EXEC master.dbo.sp_serveroption @server=N'TESTLINKEDSERVER', @optname=N'query timeout', @optvalue=N'0'
    EXEC master.dbo.sp_serveroption @server=N'TESTLINKEDSERVER', @optname=N'collation name', @optvalue=null
    EXEC master.dbo.sp_serveroption @server=N'TESTLINKEDSERVER', @optname=N'lazy schema validation', @optvalue=N'false'
    EXEC master.dbo.sp_serveroption @server=N'TESTLINKEDSERVER', @optname=N'remote proc transaction promotion', @optvalue=N'true'
