# SQL
PostgreSQL, also known as Postgres, is an open-source object-relational database management system.
* Reliable
* Feature robustness
* Adherence to SQL standards
* ACID compliance
* High concurrency without read locks.
* Best for complex and data-driven applications

PostgreSQL uses a "role" system for authentication. By default, it is set up to use ident authentication, which means it associated databases roles with matching Linux system user account.
* Default user - **postgres**

Remote connections are disbled by default. To enable them, we must update the listen_addresses setting in postgresql.conf, addd a host-bases authentication rule for the remote user and IP in pg_hba_conf and open port 5432 in our firewall.

**pg_dump** geneates a file of SQL comands to restore the database.

### PostgreSQL setup
The PostgreSQL service is normally configured automatically during installation in Ubuntu.
```bash
sudo apt update
sudo apt install postgresql
sudo systemctl status postgresql --> checks the status of the service
pg_lsclusters
sudo systemctl start postgresql --> If the cluster isn\'t running.
sudo -u postgres psql --> Enter PostgreSQL CLI
psql -U naveen -d sampledb -h localhost --> Login as a user.
sudo -i -u postgres --> switches to postgres user
psql --> psql CLI
sudo -u postgres createuser --interactive
```
```psqbash
CREATE USER naveen WITH PASSWORD 'my_password';
/du --> lists users
CREATE DATABASE sampledb;
ALTER DATABASE sampledb OWNER TO naveen;
\l --> Databases list
CREATE ROLE demo WITH LOGIN PASSWORD 'password';
```

### Roles and databases
Postgres uses the concept of "roles" to handle authentication and autherization similir to Unix. If a role exiss within Postgres, a Unix/Linux username with the same name is able to sign in as that role.


### Detail points
The Postgres authentication system by default any role log in, will have a database with same name which it can access.


### Schema
In SQL, the database schema is what describes the structure of each table, and the datatypes that each column of the table can contain. This fixed structure is what allows a database to be efficient, and consistent despite storing millions or even beillions of rows.

### INSERT
INSERT is used to add rows to a table. We can use mathematical expressions as well while inserting the values.
```
INSERT INTO table_name (column1, column2, ...) VALUES (value1, value2, ...), (value1, value2, ..);
```
### UPDATE
We use UPDATE statement to update a specific value in a table. The data we are updating has to match the data type of the columns in the table schema.

```
UPDATE table_name SET column = value_or_expr, column2 = val_or_expr, ,,, WHERE condition;
```
### DELETE
When we need to delete data from a table in the database, we can use DELETE statment, which describes the table to act on, and rows to delete using the WHERE clause.
```
DELETE FrOM table_name WHERE condition;
```
Always write and select queries before using the UPDATE and DELETE statements.
### CREATE
```
CREATE TABLE IF NOT EXISTS table_name (
column1 Datatype Tahleconstraint DEFAULT defai;t_value, 
column2 Datatype tableconstraint DEFAULT default_value,
)
```
The structure of the new table is defined by its table schema.;

##### Table DATATYPEs
* INTEGER BOOLEAN
* FLOAT, DOUBLE, REAL
* CHARACTER(num_chars), VARCHAR(num_chars), TEXT
* DATE, DATETIME
* BlOB

##### Table Constraints
Table connstraints limits what values to be inserted into that column.
* PRIMARY KEY
* AUTOINCREMENT
* UNIQUE
* NOT NULL
* CHECK
* FOREIGN KEY


### ALTER TABLE
We can add, remove, or modify coulmns and table contstraints.using ALTER TABLE.

```
Add column
ALTER TABLE table_name
ADD column Datatype OptionalTableConstraint
DEFAULT default_value;

Delete column
ALTER TABLE table_name
DROP column_to_be_deleted;

Change Table name
ALTER TABLE table_old_Nmae
REMAME table_new_name;
```

### DROP TABLE
DROP TABLE is used to delete the table permanently. This will also delete the table schema from the database as well.  
If me have another table that is dependent on columns in table we are removing then we will have to either update all the dependent tables list to remove the dependent rows or remove those tables entirely.

```
DROP TABLE IF EXISTS table_name;
```


### References
[DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-postgresql-on-ubuntu-20-04-quickstart)
