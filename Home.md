# FAB Quick Start
Under construction, diagrams to follow


Python Flask Application Builder (fab) creates "basic" applications for database crud operations quickly, with minimal coding.  Such "basic" applications can be an important element in database-oriented systems, and complement "advanced" hand-coded applications.

Pages can look like 
![generated page](https://drive.google.com/uc?export=view&id=1Q3cG-4rQ6Q6RdZppvkrQzCDhDYHnk-F6)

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
      * On Mac, you may see `xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun`
         * Solution: properly install xcode (details here)
      * On Mac, brew may encounter permissions issues (e.g, `Permission denied @ dir_s_mkdir`)
         * Though extreme cautions apply, consider [this approach](https://gist.github.com/irazasyed/7732946)
* virtualenv - see [here](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#creating-a-virtual-environment) (e.g.,  `pip install virtualenv`)

Optionally, you can get SQLite (Mac only) - download the precompiled binary zip from [here](https://www.sqlite.org/download.html)

## Create Sample `nw` project
Follow the procedure below to create this project.
Or, you can download the complete project by following ([these instructions](https://github.com/valhuber/fab-quickstart#project-installation)).

### 1 - Create Empty Project Folder and env
From the docs, this creates an empty project folder, with an env for dependencies.
We'll use `nw` for our project.
```
mkdir nw
cd nw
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
You will then be prompted for the project name and your db engine type.  With the default engine and a project named nw, you should see a structure as shown below.

### 3 - Configure Database
```
Now let's see how to use FAB on an existing database.  Let's use a sqlite version of northwind to create northwind-SQLite3:

git clone https://github.com/jpwhite3/northwind-SQLite3.git
```
The database is file `Northwind_small.sqlite`.  To use it:
1. Copy the `Northwind_small.sqlite` file to your nw folder
1. Update your config.py file to denote this database name
Your project will look something like this (you won't see the `fab_quickstart` project unless you git-cloned the project to begin with):

![generated page](https://drive.google.com/uc?export=view&id=1cUVGtZ-IZCVkQD4ruY85VSBTxMFl7OTe)

![generated page](https://drive.google.com/uc?export=view&id=1Q3cG-4rQ6Q6RdZppvkrQzCDhDYHnk-F6)


### 4 - Create Models
Now we want to show some of our northwind data, e.g., Customers.
First, you must provide model classes for SQLAlchemy.  That's a bit of work (a few dozen classes), but we can automate this with sqlacodegen, like this:
```
pip install sqlacodegen
sqlacodegen sqlite:///nw.db
```
Copy the console output into your models.py module.

### 5 - Define Views
Finally, we need to define some pages.  To do that, update the views.py module to create pages as desired (see lines 7-18):

Diagram TBD

And now we can flask run again to see our app:

### 6 - Create Admin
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

### 7 - Run Default App with Admin
Now you can run:
```
(venv)$ flask run
```


***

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

## Python IDE Setup
Python works with various debuggers; [here](https://github.com/valhuber/fab-quickstart/wiki/IDE-Setup) are setup instructions for two popular ones.