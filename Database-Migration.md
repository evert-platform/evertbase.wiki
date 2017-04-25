## Database Migration  

The migration of changes to the database is accomplished using the [Flask-Migrate](https://flask-migrate.readthedocs.io/en/latest/) extension. An easy example of setting up the migration can be found in the following tutorial. The tutorial uses PostgreSQL but the procedure is the same for SQLite3. The manage file is already contained in the repository with the name `db_manage.py`. 

To properly do migrations follow the following steps:
1. Initialise the migration by running the following command in the root directory of the app.  
    `$ python db_manage.py db init`
