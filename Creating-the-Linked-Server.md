## Overview
Generally you will want to synchronise data from a SQL Server data source on a remote server.
To access the remote data source, you need to configure a linked server on the target server.

This is typically a SQL Server or OLEDB to SQL Server linked server.
The options in the examples below have been tested. Other options may work but have not been tested.

### Example with Linked Server Name same as SQL Server Name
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
