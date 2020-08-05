# FAB Quick Start
Python Flask Application Builder (fab) creates "basic" applications for database crud operations quickly, with minimal coding.  Such "basic" applications can be an important element in database-oriented systems, and complement "advanced" hand-coded applications.

Pages can look like this:
![generated page](https://drive.google.com/uc?export=view&id=1Q3cG-4rQ6Q6RdZppvkrQzCDhDYHnk-F6)

This page is a Quick Start.  In well under an hour, you can
* __Install Python__
* __Install FAB__
* __Create and run a FAB Project using an existing database:__ here, Northwind - customers, orders, items, etc
* __Explore FAB Examples__



***

## Install Python Pre-reqs
To get started, you will need:
Python3
* __Python__
   * On Windows: just run the [installer](https://www.python.org/downloads/windows/)
   * On Mac / Unix: install with [brew](https://brew.sh) as described [here](https://opensource.com/article/19/5/python-3-default-mac#what-to-do).  You may encounter some adventures:
      * You may see `xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun`
         * Solution: properly install xcode (details [here](https://www.google.com/url?q=https%3A%2F%2Fwww.studytonight.com%2Fpost%2Fsolved-mac-os-xcrun-error-invalid-active-developer-path-missing-xcrun&sa=D&sntz=1&usg=AFQjCNF2KrJ9hAzdpm_Bti35qn_Bn06WCA))
      * Brew may encounter permissions issues (e.g, `Permission denied @ dir_s_mkdir`)
         * Solution: though _extreme_ cautions apply, consider [this approach](https://gist.github.com/irazasyed/7732946)
* __virtualenv__ - see [here](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#creating-a-virtual-environment) (e.g.,  `pip install virtualenv`)

Optionally, you can get SQLite (Mac only) - download the precompiled binary zip from [here](https://www.sqlite.org/download.html)

## Create Sample `nw` project
Follow the procedure below to create a new FAB project.

Or, you can download the completed project by following [these instructions](https://github.com/valhuber/fab-quickstart#project-installation), and then just read on to see how it was _originally_ created.

### 1 - Create Empty Project Folder and env
From the [FAB docs](https://www.google.com/url?q=https%3A%2F%2Fflask-appbuilder.readthedocs.io%2Fen%2Flatest%2Finstallation.html&sa=D&sntz=1&usg=AFQjCNEUW0UMxjnGD_lI2k5E1QNTHZA8bQ), this creates an empty project folder, with a `venv` for dependencies.
We'll use `nw` for our project.
```
mkdir nw
cd nw
virtualenv venv
# windows .env\Scripts\activate
source venv/bin/activate
```
Note: You can `deactivate` this `venv`, but you must reactivate using the last command above whenever you wish to work on the project again.

### 2 - Create Default Project
```
# install fab (and dependencies), and create a default empty fab app
pip install flask-app-builder
flask fab create-app
# pip freeze > requirements.txt -- lists venv dependencies, for rebuild
```
You will then be prompted for the project name and your db engine type.  With the default engine and a project named `app`, you should see a structure as shown below.

### 3 - Configure Database
Now let's see how to use FAB on an existing database.  Let's use a sqlite version of northwind to create northwind-SQLite3:
```
git clone https://github.com/jpwhite3/northwind-SQLite3.git
```
The database is file `Northwind_small.sqlite`.  To use it:
1. Copy the `Northwind_small.sqlite` file to your nw folder
1. Update your `config.py` file to denote this database name

Your project will look something like this (you won't see the `fab_quickstart` project unless you git-cloned the project to begin with):

![generated page](https://drive.google.com/uc?export=view&id=1Q3cG-4rQ6Q6RdZppvkrQzCDhDYHnk-F6)

![fab_quickstart project](https://drive.google.com/uc?export=view&id=1cUVGtZ-IZCVkQD4ruY85VSBTxMFl7OTe)

https://drive.google.com/file/d/1Q3cG-4rQ6Q6RdZppvkrQzCDhDYHnk-F6/view?usp=sharing
https://drive.google.com/file/d/1cUVGtZ-IZCVkQD4ruY85VSBTxMFl7OTe/view?usp=sharing


### 4 - Create Models
Now we want to show some of our northwind data, e.g., Customers.
First, you must provide model classes for SQLAlchemy.  That's a bit of work (a few dozen classes), but we can automate this with sqlacodegen, like this:
```
pip install sqlacodegen
sqlacodegen sqlite:///Northwind_small.sqlite
```
Copy the console output into your models.py module.

### 5 - Define Views
Finally, we need to define some pages.  We can do that by hand, or [use __fab_quickstart__](https://github.com/valhuber/fab-quickstart#fab-quick-start---build-viewspy).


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