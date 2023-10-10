Install and configure PostgreSQL
[PostgreSQL](https://www.postgresql.org/) (also known as Postgres) is an object-relational database system that has the features of traditional commercial database systems with enhancements to be found in next-generation database management systems (DBMS).

## Installation
To install PostgreSQL, run the following command in the command prompt:

`sudo apt install postgresql`

The database service is automatically configured with viable defaults, but can be customised based on your specific needs.

## Configuration
PostgreSQL supports multiple client authentication methods. In Ubuntu, peer is the default authentication method used for local connections, while scram-sha-256 is the default for host connections (this used to be md5 until Ubuntu 21.10). Please refer to the [PostgreSQL Administrator’s Guide](http://www.postgresql.org/docs/current/static/admin.html) if you would like to configure alternatives like Kerberos.

The following discussion assumes that you wish to enable TCP/IP connections and use the MD5 method for client authentication. PostgreSQL configuration files are stored in the /etc/postgresql/<version>/main directory. For example, if you install PostgreSQL 14, the configuration files are stored in the /etc/postgresql/14/main directory.

Tip:
To configure IDENT authentication, add entries to the /etc/postgresql/*/main/pg_ident.conf file. There are detailed comments in the file to guide you.

By default only connections from the local system are allowed, to enable all other computers to connect to your PostgreSQL server, edit the file /etc/postgresql/*/main/postgresql.conf. Locate the line: #listen_addresses = ‘localhost’ and change it to *:

`listen_addresses = '*'`  
Note:
‘*’ will allow all available IP interfaces (IPv4 and IPv6), to only listen for IPv4 set ‘0.0.0.0’ while ‘::’ allows listening for all IPv6 addresses.  

For details on other parameters, refer to the configuration file or to the [PostgreSQL documentation](https://www.postgresql.org/docs/) for information on how they can be edited.

Now that we can connect to our PostgreSQL server, the next step is to set a password for the postgres user. Run the following command at a terminal prompt to connect to the default PostgreSQL template database:

`sudo -u postgres psql template1`    
The above command connects to PostgreSQL database template1 as user postgres. Once you connect to the PostgreSQL server, you will be at an SQL prompt. You can run the following SQL command at the psql prompt to configure the password for the user postgres.

`ALTER USER postgres with encrypted password 'your_password';`  
After configuring the password, edit the file /etc/postgresql/*/main/pg_hba.conf to use scram-sha-256 authentication with the postgres user, allowed for the template1 database, from any system in the local network (which in the example is 192.168.122.1/24) :

(...)
Finally, you should restart the PostgreSQL service to initialise the new configuration. From a terminal prompt enter the following to restart PostgreSQL:

`sudo systemctl restart postgresql.service`

Warning:
The above configuration is not complete by any means. Please refer to the [PostgreSQL Administrator’s Guide](http://www.postgresql.org/docs/current/static/admin.html) to configure more parameters.

You can test server connections from other machines by using the PostgreSQL client as follows, replacing the domain name with your actual server domain name or IP address:  

```Bash
sudo apt install postgresql-client
psql --host your-servers-dns-or-ip --username postgres --password --dbname template1
```

## Backups
PostgreSQL databases should be backed up regularly. Refer to the [PostgreSQL Administrator’s Guide](http://www.postgresql.org/docs/current/static/backup.html) for different approaches.

Resources
As mentioned above, the [PostgreSQL Administrator’s Guide](http://www.postgresql.org/docs/current/static/admin.html) is an excellent resource. The guide is also available in the postgresql-doc package. Execute the following in a terminal to install the package:

sudo apt install postgresql-doc
This package provides further man pages on postgresql ‘dblink’ and ‘server programming interface’ as well as the html guide that you’d find upstream. To view the guide enter xdg-open /usr/share/doc/postgresql-doc-*/html/index.html or point your browser at it.

For general SQL information see the O’Reilly books [Getting Started with SQL: A Hands-On Approach for Beginners](http://shop.oreilly.com/product/0636920044994.do) by Thomas Nield as an entry point and [SQL in a Nutshell](http://shop.oreilly.com/product/9780596518851.do) as a quick reference.

Also, see the [PostgreSQL Ubuntu Wiki](https://help.ubuntu.com/community/PostgreSQL) page for more information.


#### Source

[https://ubuntu.com/server/docs/databases-postgresql](https://ubuntu.com/server/docs/databases-postgresql)