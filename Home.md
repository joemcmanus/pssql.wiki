Introduction
pssql is very easy to use, simply run pssql.py and a query prompt appears up.

There are a few options/

Details
running help will show you the options

[joe@localhost ~]$ ./pssql.py 
Python MS SQL Client
--------------------
Query : help
pssql: Command Line MS SQL Server Client 
version 0.2 Joe McManus 
Usage: ./pssql.py (optional: dbUser dbPass dbName dbHost !overrides setting in mssql.conf) 
 -- commands: 
        paging  Sets page break on or off, similar to more 
        log     turns logging on or off
        quit    Exits prompt 
        help    displays this message 

Query : 
Terms - Privacy - Project Hosting Help


Database Definition / Optional 
The database connection details can be saved in the file mssql.conf.

The can also be passed in on the command line, i.e. ./pssql.py user pass dbName localhost

Details
Options are set in the mssql.conf file like in the example below.

[mssql]
host = 127.0.0.1
user = root
pass = admin
dbName = exampleDB