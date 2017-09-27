# Persistence backend with Python 

This template is used by [Telosys](http://telosys.org/) to generate a Python persistence backend.

You will need this template if you want to generate a Restful API or an MVC web app in Python with Telosys : 
* API Rest : **https://github.com/telosys-templates-v3/python-web-rest-bottle**
* MVC web app : **https://github.com/telosys-templates-v3/python-web-mvc-bottle**

## Requirements : 

* pip : Tool for installing Python packages (already installed when downloading Python).
* Python 3.x
* SQLAlchemy 1.2 ( must be installed with 'pip' )
* Unittest ( must be installed with 'pip' )

## Getting started

### 1. Install Python 3.x

### 2. Generate your code with the current bundle

* Download the bundle containing the templates

* Generate the code with Telosys

### 3. Install Bottle, SQLAlchemy and Unittest

Commands are the same with Windows, MAC OS and Linux.

* `pip install bottle`
* `pip install sqlalchemy`
* `pip install unittest`

### 4. Configure the project with your database

* _If you have not already a database :_ 

  Run`python create_database.py` to get an SQLite database based on your model. It will be named **database.sqlite**.

* _If you have your proper database :_ 

  Change the **database_file** in **commons/config.py** with the URL of your database.
 
  You can also change in the same file the value of **database_url** with the type of your database:  sqlite, postgresql, mysql, oracle, mssql 

  Here is the syntax :
  `dialect+driver://username:password@host:port/database`

  See this [documentation](http://docs.sqlalchemy.org/en/latest/core/engines.html) of SQLAlchemy for further information

### 5. Launch the unit tests

If you want to check your application before used it, you can launch the unit tests

* Initialize your database with values for unit testing
Run : `python init_database.py`

* Launch the unit tests of all the tables 
Run : `python run_tests.py`


That's it !
