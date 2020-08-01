# FAB Quick Start
Under construction, diagrams to follow


Python Flask Application Builder (fab) creates "basic" applications for database crud operations quickly, with minimal coding.  Such "basic" applications can be an important element in database-oriented systems, and complement "advanced" hand-coded applications.  Pages can look like (this)[https://drive.google.com/uc?export=view&id=1Q3cG-4rQ6Q6RdZppvkrQzCDhDYHnk-F6):

<img src="https://drive.google.com/uc?export=view&id=1Q3cG-4rQ6Q6RdZppvkrQzCDhDYHnk-F6"
     alt="Sample Page"
     style="float: right; margin-right: 10px; width:50" />

This page is a Quick Start.  In about an hour, you can install Python and FAB, and
* **Create Hello World:** create the "Hello World" app (generate web app for admin data - users, roles, etc)
* **Use an Existing Database:** create an app on your own database (here, Northwind - customers, orders, items, etc)
* **Explore Examples**



***

## Install Pre-reqs
To get started, you will need:
Python3
* On Windows: just run the [installer](https://www.python.org/downloads/windows/)
   * On Mac / Unix: install with [brew](https://brew.sh) as described [here](https://opensource.com/article/19/5/python-3-default-mac#what-to-do)
      * On Mac, you may see xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun
         * Solution: properly install xcode (details here)
      * On Mac, brew may encounter permissions issues (e.g, `Permission denied @ dir_s_mkdir')
         * Though extreme cautions apply, consider [this approach](https://gist.github.com/irazasyed/7732946)
* SQLLite - pre-installed on mac, or, download the precompiled binary zip from [here](https://www.sqlite.org/download.html)
* virtualenv - see [here](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#creating-a-virtual-environment) (e.g.,  `pip install virtualenv`)

## Create Hello World
### 1 - Create Empty Project Folder and env
From the docs, this creates an empty project folder, with an env for dependencies:
```
mkdir myproject
cd myproject
virtualenv venv
# windows .env\Scripts\activate
source venv/bin/activate
```
Note: You can `deactivate` this venv, but you must reactivate using the last command above whenever you wish to work on the project again.

### 2 - Create Default Project
```
# install fab (and dependencies), and create a default empty fab app
pip install flask-app-builder
flask fab create-app
# pip freeze > requirements.txt -- lists venv dependencies, for rebuild
```
You will then be prompted for the project name and your db engine type.  With the default engine and a project named my_fab_app, that should create a project structured like this:

### 3 - Configure Default Project
In most cases, you'd edit the file above to designate your database location, etc.  But for our first project, we just accept the defaults.

### 4 - Create Admin
The fab system can create tables in your database for authenticating and authorizing users (tables such as ab_user, ab_user_role, etc).  You create these as follows:
```
(venv)$ cd my_fab_app
(venv)$ export FLASK_APP=app
(venv)$ flask fab create-admin
Username [admin]:
User first name [admin]:
User last name [user]:
Email [admin@fab.org]:
Password:
Repeat for confirmation:
```
This creates your database and tables.  The name of the database is my_fab_app/app.db, per line 16 of config.py, shown above.  The table names are from fab. 
You can verify it like this (mac/unix only):
```
sqlite3 app.db
> select * from ab_user;
```

### 5 - Run Default App with Admin
Now you can run:
```
(venv)$ flask run
```


***

## Use an Existing Database
Now let's see how to use FAB on an existing database.  Let's use a sqlite version of northwind to create northwind-SQLite3:

```
git clone https://github.com/jpwhite3/northwind-SQLite3.git
```
The database is file Northwind_small.sqlite.
Creata a new FAB project: follow  steps 1 and 2 above, using folder fab_nw and app name nw.   Then, as shown below:
1. Copy the Northwind_small.sqlite file to your nw folder
1. Rename it to nw.db
1. Update your config.py file to denote this database name
1. Follow step 4 above to Create Admin, and step 5 to Run Default App with Admin

### Create Models
Now we want to show some of our northwind data, e.g., Customers.
First, you must provide model classes for SQLAlchemy.  That's a bit of work (a few dozen classes), but we can automate this with sqlacodegen, like this:
```
pip install sqlacodegen
sqlacodegen sqlite:///nw.db
```
Copy the console output into your models.py module, as shown below:

### Define Views
Finally, we need to define some pages.  To do that, update the views.py module to create pages as desired (see lines 7-18):

Diagram TBD

And now we can flask run again to see our app:

## Explore Samples
FAB contains a number of samples you can explore.  Set it up like this:
```
mkdir fab
cd fab
git clone https://github.com/dpgaspar/Flask-AppBuilder.git

# Prepare your examples environment:

cd fab/Flask-AppBuilder/examples

# required only for the first example
virtualenv venv
source venv/bin/activate
(venv)$ pip install flask-appbuilder
```
Ensure that venv is under the examples folder.
Once you have prepared your examples environment, you can run each app like this (here using composite_keys as an example):
```
(venv)$ cd composite_keys
(venv)$ export FLASK_APP=app
(venv)$ flask fab create-admin

# if exists, populate test data
# in some cases, correct import errors (use app, not .app)
(venv)$ python testdata.py

(venv)$ flask run
```


***

## Debugging
Python works with a number of debuggers, such as PyCharm.  You can use these to debug your own code, or to explore the internal operation of FAB.

### PyCharm
For example, you can install the community version of PyCharm, and then use Run > Edit Configurations... to set up a flask environment as shown below (courtesy Miguel Grinberg), as sown below.  This enables you to run or debug a flask application (here, composite_keys):

### VSCode
You can also use VSCode.   Install it, and Customize > Tools and lanaguages > Python:

Next, create a workspace, and add your project (e.g., nw).  VSCode will ask to activate your venv, say yes.
To run your fab app, open a terminal window:

You can debug your own code.  Create a debug launch configuration, and select python / currently active file:

You can now run the currently selected file in the debugger:

#### VSCode - Possible Issues
You may also observe module not found bugs, like this:

Per this, you can fix it by setting python.analysis.disabled to inherit-non-class as follows:

You may also see import errors such as ImportError: No module named xxx.  Check your launch configuration for "env": {"PYTHONPATH": "${workspaceRoot}"}:
