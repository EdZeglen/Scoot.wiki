#Scoot.data

[this document is under review and not considered working or reliable at this time]

Introduction
------------

Data access is controlled via the Scoot.data() method. This method creates data controllers based on the type of data.

Data
----

	Scoot.data(type, location, name)

Scoot.**data**() returns data controllers for the type specified. There are currently three data controller types you can create.

Where the type is one of three words, "JSON", "XML" or "ADO" which specify the type of data controller you want to create.
The location is required and the name is optional depending on which controller type you are creating. This document
will present examples of each type, cover the features of each type and give sample usage for all three.

* Scoot.data("JSON", location, name)
* Scoot.data("XML", location, name)
* Scoot.data("ADO", location)

Scoots native (and preferred) data format is JSON, however it can also read from XML and make ADO calls (returning JSON for processing).

To make ADO database calls the proper drivers need to be installed locally. Using ODBC (and / or DSNs) the ADO controller provides access to many different types of data stores; including but not limited to Excel files, .CSV files, Access databases and SQL Server databases. If you can provide a valid connectionstring the controller can use it. When creating an ADO controller the *lcoation* parameter is the connectionstring.

JSON
----

Scoot.data**("JSON")** is the most common use of Scoot.**data**() It is for loading JSON data from a file 
and doing something with it. If you have a  **users.json** file inside your /data folder you can load its 
JSON objects into a standard JavaScript array or Knock Out observable array.

JSON Controller Methods
-----------------------

###Open

	.open(mapindex, into)

The **.open()** method has an **optional** *mapindex* parameter for sepcifiying witch property of the 
object should be considered the "id". This is only needed if you are treating the file
data like a database table. It allows Scoot to pretend a JSON file is a table with a primary key. In further
examples it will be illustrated how to add and update data with this "id" field. 

Many times it is not used and only the *into* parameter is presented. The into parameter is an array to fill with data. This can be a standard JavaScript array or a page-bound Knock Out observable array as shown below. Here two lines of code have populated the **self.users** observable array.

####Sample Usage

```javascript
var ViewModel = function (oPage){
	var self = this;

	self.page = oPage;
	self.datalocation = self.page.parentfolder() + "\\data\\";

	self.users = ko.observableArray([]); // where to store things and what to bind the page to

	self.Init = function ()
		self.LoadUsers();
	}

	self.LoadUsers = function () {

		// create a JSON controller called _users.
		var _users = Scoot.data("JSON", self.datalocation, "users");
		
		// open the user file and load its contenst into the array immediately.
		_users.open(self.users); 
		
	}

	
}

...
function BindToPage() {
    var vm = new ViewModel(objPage);
    ko.applyBindings(vm);
    vm.Init();
}

$(document).ready(function () {
    objPage.load(BindToPage);
});
...

```

Shown above the type is "JSON", the *location* is self.datalocation and the *name* is users. This instructs Scoot to return a JSON controller attached to a file called "users.json" in a *folderspec* of self.datalocation. If this file exists it is loaded and parsed into JSON objects and returned as an array.

###Update

	.update(data, asname)

The .update() method

###Update Table

	.updatetable(index, data)

The .updatetable() method

###Add

	.add(obj)

###Query

	.query(field, value)

###Narrow

	.narraow(field, value)
	
###Get

This is not implemented

###Post

This is not implemented

XML
---

	Scoot.data("XML", name, location)

Scoot.data**("XML")** is for loading XML data from a file and doing something with it. If you have a  **users.xml** 
file inside your /data folder you can load JSON objects from the XML into a Knock Out observable array.

####Sample Usage

```javascript
var ViewModel = function (oPage){
	var self = this;

	self.page = oPage;
	self.datalocation = self.page.parentfolder() + "\\data\\";

	self.users = ko.observableArray([]); // where to store things and what to bind the page to

	self.Init = function ()
		self.LoadUsers();
	}

	self.LoadUsers = function () {

		// create a query object from Scoot.data of type ADO with the specified connection.
		var _users = Scoot.data("XML", self.datalocation, "users");

		// open the user json file and load its contenst into the array immediately.
		_users.open(sql, self.users); 
		
	}
}

...
function BindToPage() {
    var vm = new ViewModel(objPage);
    ko.applyBindings(vm);
    vm.Init();
}

$(document).ready(function () {
    objPage.load(BindToPage);
});
...

```

Shown above the type is Scoot.data *type* is XML the *name* is users and the *location* is self.datalocation.  
This instructs Scoot to return a JSON controller attached to a file called "users.xml" in a *folderspec* of self.datalocation. 
If this file exists, it is loaded and parsed into JSON Objects and returned.

ADO
---

Scoot.data**("ADO")**

####Sample Usage

```javascript
var ViewModel = function (oPage){
	var self = this;

	self.page = oPage;
	self.dataconn = self.page.shared("mayapplication").dataconn;

	self.users = ko.observableArray([]);

	self.Init= function ()
		self.LoadUsers();
	}

	self.LoadUsers = function () {

		// create a query object from Scoot.data of type ADO with the specified connection.
		var _query = Scoot.data("ADO", self.dataconn);

                // a very simple SQL query.  
                var sql = "SELECT * FROM Users WHERE [Status] = 1 ORDER BY LastName ";

		// open the user json file and load its contenst into the array immediately.
		_query.open(sql, self.users); 
		
	}

}
...
function BindToPage() {
    var vm = new ViewModel(objPage);
    ko.applyBindings(vm);
    vm.Init();
}

$(document).ready(function () {
    objPage.load(BindToPage);
});
...
```


while these exist they should not be used, are they accessible???
_Scoot.ADOConnection, _Scoot.XMLConnection _Scoot.ADOConnection
