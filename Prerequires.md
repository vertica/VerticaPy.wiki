- [Python Version](#python-version)
- [Standard Libraries](#standard-libraries)
- [Installation](#installation)
- [Connection to the Database](#connection-to-the-database)
  * [ODBC](#odbc)
  * [JDBC](#jdbc)

## Python Version

<b>Vertica-ML-Python</b> works with Python2 and Python3 and it will try to be adapted for both if it is possible.

## Standard Libraries

<b>Vertica-ML-Python</b> library is only using the standard <b>Python</b> libraries such as <b>pyodbc</b>, <b>matplotlib</b>, <b>time</b>, <b>shutil</b> (only for Python3) and <b>numpy</b>. If one is missing, you can use the following command in your terminal to install it:
``` 
root@ubuntu:~$ pip install pyodbc
```
Other libraries can be used as <b>anytree</b> for tree visualization or <b>sqlparse</b> for SQL indentation but they are <i>optional</i>.

## Installation

<b>Vertica-ML-Python</b> doesn't really need installation. <br>
To import easily the <b>Vertica-ML-Python</b> library from anywhere in your computer just copy paste the ENTIRE <b>vertica_ml_python</b> folder in the <b>site-package</b> folder of the Python framework. In the MAC environment, you can find it in: <br> <b>/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages</b> <br>

Another way is to call the library from where it is located. <br>

You can then import each library element using a simple syntax.
```
# to import the RVD
from vertica_ml_python import RVD
# to import the logistic regression
from vertica_ml_python import logistic_reg
```

Everything is well detailed in the following documentation.

## Connection to the Database

This step is useless if <b>pyodbc</b> is already installed and you have a DSN in your machine. With this configuration, you do not need to manually create a cursor. It is possible to create a RVD using directly the DSN.

### ODBC

To connect to the database, the user can use an ODBC connection to the <b>Vertica</b> database. <b>pyodbc</b> provides a cursor that will point to the database. It will be used by the <b>Vertica-ML-Python</b> to create all its objects.
```
import pyodbc

# Connection using all the DSN information
driver="/Library/Vertica/ODBC/lib/libverticaodbc.dylib"
server="xx.xxx.xx.xx"
database="testdb"
port="5433"
uid="dbadmin"
pwd="XxX"
dsn=("DRIVER={};SERVER={};DATABASE={};PORT={};UID={};PWD={};").format(
				driver,server,database,port,uid,pwd)
cur=pyodbc.connect(dsn).cursor()

# Connection using directly the DSN
dsn=("DSN=VerticaDSN")
cur=pyodbc.connect(dsn).cursor()
```

### JDBC

The user can also use a JDBC connection to the <b>Vertica</b> database. For example, <b>jaydebeapi</b> provides the cursor used by <b>Vertica-ML-Python</b>.
```
import jaydebeapi

uid="dbadmin"
pwd="XxX"
driver="/Library/Vertica/JDBC/vertica-jdbc-9.0.1-0.jar" #Path to JDBC Driver
url='jdbc:vertica://10.211.55.14:5433/'
name='com.vertica.jdbc.Driver'
cur=jaydebeapi.connect(name,[url,uid,pwd],driver).cursor()
```

<b> Sample Code for Windows </b>

```
import jaydebeapi
connection = jaydebeapi.connect('com.vertica.jdbc.Driver', 'jdbc:vertica://<server_address>:<server_port>/<database_name>',['dbadmin','xxxxxxx'], 'C:/Users/Downloads/vertica-jdbc-9.1.0-0.jar') #Path to JDBC Driver
cur = connection.cursor()
cur.execute("select * from tables;")
result = cur.fetchall()
print(result)
connection.close()

```

## Connection parameters to be set

Two important parameters to set in creation connection is '''ConnectionLoadBalance''' and '''BackupServerNode'''.

Details about these parameters can be found in the below link 

[JDBC Connection Properties](https://my.vertica.com/docs/9.1.x/HTML/index.htm#Authoring/ConnectingToVertica/ClientJDBC/JDBCConnectionProperties.htm)

[ODBC Connection Properties](https://my.vertica.com/docs/9.1.x/HTML/index.htm#Authoring/ConnectingToVertica/ClientODBC/DSNParameters.htm)
