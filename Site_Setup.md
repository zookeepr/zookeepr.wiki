What an admin does to bring up the site for a conference.

1.  edit lca_info.py file - all kinds of stuff in there.   
todo: default_email='foo@bar.com', use that for all email settings.

Create the database:  
$ sudo apt-get install postgresql python-psycopg2  
$ sudo su postgres  
$ psql  
postgres=# CREATE DATABASE dbname;  
postgres=# CREATE USER user WITH PASSWORD 'pw';  
postgres=# GRANT ALL PRIVILEGES ON DATABASE dbname to user;  


