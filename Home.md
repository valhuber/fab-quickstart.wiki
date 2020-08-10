# FAB Quick Start Guide
[Python Flask Application Builder (fab)](https://flask-appbuilder.readthedocs.io/en/latest/) creates "basic" applications for database crud operations quickly, with minimal coding.  Typical fab pages can look like this:

1. __Multi-page:__ apps incude 1 page per table
1. __Multi-table:__ pages include `related_views` for each related child table, and join in parent data
1. __Favorite field first:__ first-displayed field is "name", or _contains_ "name" (configurable)
1. __Predictive joins:__ favorite field of each parent is shown (product _name_ - not product _id_)
1. __Ids last:__ such boring fields are not shown on lists, and at the end on other pages

![generated page](https://drive.google.com/uc?export=view&id=1Q3cG-4rQ6Q6RdZppvkrQzCDhDYHnk-F6)

This is the __FAB Quick Start Guide__.  In about 15 minutes, we'll
1. __Install__ Python and FAB, and
1. __Create the application__ above using an existing database called `Northwind` (customers, orders, items, etc).



***

## Install Python Pre-reqs
To get started, you will need:
Python3
* __Python__
   * On Windows: just run the [installer](https://www.python.org/downloads/windows/)
   * On Mac / Unix: install with [brew](https://brew.sh) as described [here](https://opensource.com/article/19/5/python-3-default-mac#what-to-do).
      * You may encounter some adventures - 
[try these tips](https://github.com/valhuber/fab-quickstart/wiki/Mac-Python-Install-Issues)
* __virtualenv__ - a best practice for keeping Python / libraries separate for each project.  Install as described [here](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#creating-a-virtual-environment) (basically,  `pip install virtualenv`)
* __IDE:__ Python works with various debuggers; [here](https://github.com/valhuber/fab-quickstart/wiki/IDE-Setup) are setup instructions for two popular ones.  The screen shot below is VSCode.


## Create Sample `nw` project
Follow the procedure below to create a new FAB project.

Or, you can download the completed project by following [these instructions](https://github.com/valhuber/fab-quickstart#project-installation), and then just read on to see how it was _originally_ created.

### 1 - Create Empty Project Folder and env
From the [FAB docs](https://www.google.com/url?q=https%3A%2F%2Fflask-appbuilder.readthedocs.io%2Fen%2Flatest%2Finstallation.html&sa=D&sntz=1&usg=AFQjCNEUW0UMxjnGD_lI2k5E1QNTHZA8bQ), this creates an empty project folder, with a `venv` for dependencies.
We'll use `nw` for our project directory name.
```
mkdir nw
cd nw
virtualenv venv
# windows .env\Scripts\activate
source venv/bin/activate
```
Note: You can `deactivate` this `venv`, but you must reactivate using the last command above whenever you wish to work on the project again.

### 2 - Create Empty fab Project
```
# install fab (and dependencies), and create a default empty fab app
pip install flask-appbuilder
flask fab create-app
# pip freeze > requirements.txt -- lists venv dependencies, for rebuild
```
You will then be prompted for the project name and your db engine type.  With the default engine and a project named `app`, you should see a structure as shown below.

We now have a well-formed empty project.  We now need to acquire and __configure a database__, set up SQLAlchemy ORM __`models.py`__, and define our pages with __`views.py`__.

### 3 - Configure Database
To get the database:
1. <a id="raw-url" target="_blank" href="https://github.com/valhuber/fab-quickstart/blob/master/nw/Northwind_small.sqlite">Download this file</a>, a sqlite version of Northwind.
1. Copy it to your `app' folder
1. Update your `config.py` file to denote this database name (illustrated below)

Your project will look something like this (you won't see the `fab_quickstart` folder unless you git-cloned the project to begin with):

![fab_quickstart project](https://drive.google.com/uc?export=view&id=1cUVGtZ-IZCVkQD4ruY85VSBTxMFl7OTe)

#### Key FAB inputs: `models.py` and `views.py`
FAB requires that we edit __2 key files__ to make our "empty" project interact with the database:

1. `models.py` file - describes your database tables.  You can build models with tools like [sqlacodegen](https://www.google.com/url?q=https%3A%2F%2Fpypi.org%2Fproject%2Fsqlacodegen%2F&sa=D&sntz=1&usg=AFQjCNHZ3ERjfnSO8MA8V20gzLjfeBaIxw).  The file contains segments like this for each table:
```
class OrderDetail(BaseMixin, Model):
    __tablename__ = 'OrderDetail'

    Id = Column(String(8000), primary_key=True)
    OrderId = Column(Integer, ForeignKey("Order.Id"), nullable=False)
    Order = relationship("Order")
    ProductId = Column(Integer, ForeignKey("Product.Id"), nullable=False)
    Product = relationship("Product")
    UnitPrice = Column(DECIMAL, nullable=False)
    Quantity = Column(Integer, nullable=False)
    Discount = Column(Float, nullable=False)
```

Note the ```ForeignKey / relationship``` code.  To get multi-table pages, either
add such code to the ```models.py``` file, or (better) add foreign keys to your database.

2. `views.py` file - used by fab to generate pages.  It consists of segments like this for each page:
```
class OrderModelView(ModelView):
   datamodel = SQLAInterface(Order)
   list_columns = ["ShipName", "Customer.CompanyName", ... "EmployeeId", "CustomerId"]
   show_columns = ["ShipName", "Customer.CompanyName", "OrderDate", ... "ShipCountry", "Id", "EmployeeId", "CustomerId"]
   edit_columns = ["ShipName", "OrderDate",... "ShipCountry", "Id", "EmployeeId", "CustomerId"]
   add_columns = ["ShipName", "OrderDate", ... "ShipCountry", "Id", "EmployeeId", "CustomerId"]
   related_views = [OrderDetailModelView]

appbuilder.add_view(
      OrderModelView, "Order List", icon="fa-folder-open-o", category="Menu")
```

The following sections show how to __use generators to avoid the tedious hand creation__ of the `views.py` and the `models.py` files.

### 4 - Create `models.py`
You must provide model classes for SQLAlchemy.  That's a bit of work (a few dozen classes), but we can automate this with [sqlacodegen](https://www.google.com/url?q=https%3A%2F%2Fpypi.org%2Fproject%2Fsqlacodegen%2F&sa=D&sntz=1&usg=AFQjCNHZ3ERjfnSO8MA8V20gzLjfeBaIxw), like this:
```
pip install sqlacodegen
sqlacodegen sqlite:///Northwind_small.sqlite
```
Copy the console output into your `models.py` module.

### 5 - Define `views.py`
Finally, we need to define some pages.  That's also a bit of work to do that by hand, so let's [use __fab_quickstart__](https://github.com/valhuber/fab-quickstart#fab-quick-start---build-viewspy)
to create the `views.py` file from the `models.py` file:

```
pip install -i https://test.pypi.org/simple/ FAB-Quickstart
fab-quickstart
```
Copy the console output to your `app/views.py` file.

### 6 - Create Admin
The FAB system can create tables in your database for authenticating and authorizing users (tables such as `ab_user`, `ab_user_role`, etc).  You create these as follows:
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
This creates your database and tables. You can verify it like this (mac/unix only):
```
sqlite3 Northwind_small.sqlite  # mac only
> select * from ab_user;
```

### 7 - Run `nw' App
You've now created a app with a dozen pages or so; run it like this:
```
(venv)$ cd nw
(venv)$ export FLASK_APP=app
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
