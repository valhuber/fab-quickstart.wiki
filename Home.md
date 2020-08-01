# FAB Quick Start
Python Flask Application Builder (fab) creates "basic" applications for database crud operations quickly, with minimal coding.  Such "basic" applications can be an important element in database-oriented systems, and complement "advanced" hand-coded applications.

This page is a Quick Start.  In about an hour, you can install Python and FAB, and
* Create Hello World: create the "Hello World" app (generate web app for admin data - users, roles, etc)
* Use an Existing Database: create an app on your own database (here, Northwind - customers, orders, items, etc)
* Explore Examples

## Install Pre-reqs
To get started, you will need:
Python3
* On Windows: just run the installer
** On Mac / Unix: install with brew as described here
** On Mac, you may see xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun
*** Solution: properly install xcode (details here)
* SQLLite - pre-installed on mac, or, download the precompiled binary zip from here
* virtualenv - see here (e.g.,  pip install virtualenv)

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
Note: You can deactivate this venv, but you must reactivate using the last command above whenever you wish to work on the project again.

### 2 - Create Default Project
1.  install fab (and dependencies), and create a default empty fab app
```
pip install flask-app-builder
flask fab create-app
```
1. pip freeze > requirements.txt -- lists venv dependencies, for rebuild
You will then be prompted for the project name and your db engine type.  With the default engine and a project named my_fab_app, that should create a project structured like this:

1. - Configure Default Project
In most cases, you'd edit the file above to designate your database location, etc.  But for our first project, we just accept the defaults.
4 - Create Admin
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

5 - Run Default App with Admin
Now you can run:
```
(venv)$ flask run
```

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

