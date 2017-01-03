#Scoot.page()

[this document is under review and not considered working or reliable at this time]

Introduction
------------

The Scoot.**page**() object controls all of the **page-level** activity (and some of the application-level activity) in the .HTA file. It provides page-level data management through the page.values collection and application-level data management through the page.shared collection. 

When building a Scoot application it is often best to think of each .HTA file (and Scoot.**page**() object therein) as a controller of one aspect of your application. For instance, you might have a Pages\ManageUsers.hta for managing user accounts, a Pages\ManageReports.hta for managing reports and a Pages\ManageSettings.hta for managing application settings all under one InventoyApp1.hta root document. So that after the user starts your application with the InventoyApp1.hta, they can "Manage Users", "Manage Reports" and "Manage Settings".

It is the power of Scoot.page() object that allows all this to happen in a simple, en-capsulized and re-usable manner.


Initialization
------

    Scoot.page(name, isroot, sharedspec);

When instantiating a Scoot.**page**() the *name* parameter must match the name of the .HTA file (without the file extension). If your file is named **MyCoolApp.hta** then the *name* is **MyCoolApp**. 

The *isroot* parameter must be set to true for the starting page of your application. This will be the page the user has a shortcut to and the page that kicks everything off; your applications **home** page. It is very important that this Boolean be set correctly based on the page itself and where it is in your application's hierarchy. If its set to false then the Scoot.page() object will know that it must look elsewhere to get its shared data collection. 

The *data* parameter specifies the name of a folder under the page itself that contains the **_pages_shared.json** file. This file is how Scoot persists data across pages. It is a standard JSON file and you may edit it as necessary for your application. Your file will not look like anyone elses because your application is not like anyone elses.

####Sample Use(s)

```javascript

// the home page of a Scoot application started from InventoryApp1.hta
var objPage = Scoot.page("InventoryApp1", true, "data"); 

// a sub-page in Pages/ManageUsers.hta that is only accessed from the InventoryApp1.hta root page.
var objPage = Scoot.page("ManageUsers", false, "data"); 
```

Init
----

    page.init(isroot, sharedspec)

Scoot.page().**init**() is called **automatically** for you upon instantiation of the page object and there is no need to ever call this in normal use. It is possible that if you are updating shared or page-level data that you may need to call this method, but for everyday usage you will never need to. See "special circumstances" [which I have yet to write].

Value
-----

    page.value(name, value)

Scoot.page.**value**() provides immediate read and write access to **page-level** data. 

In the illustration below we are using the page.value collection to populate a "document type" drop-down list. This is a good example of when to use page-level data. 

####Sample Usage

Let's say that this is in the **ManageDocs.json** file that is in the same folder as the **ManageDocs.hta** file.

```javascript
{
    "items": {
         "doctypes": [ 
            { "name" : "PDF", "value": ".pdf" },
            { "name" : "Test", "value": ".txt" },
            { "name" : "CSV", "value": ".csv" }
        ],
        "selecteddoctype": ".txt"
    }
}
```

This is a snippet of some of the HTML inside the ManageDocs.hta

```html
...
<label>Select a Document Type</label>
<select class="form-control" data-bind="options: doctypes, optionsText: 'name'"></select>
...
```

This is a snippet of some JavaScript inside the ManageDocs.hta

```javascript

...

var ViewModel = function (oPage) {
    var self = this;

    self.page = oPage;
    self.doctypes = ko.observableArray([]);

    self.Init = function () {
        // as soon as the knock out binds, your drop down is populated.
        self.doctypes(self.page.value("doctypes"));
        // set the selecteddoctype to PDF 
        self.page.value("selecteddoctype",".pdf"); 
    }
}

...

```

When something in your application doesn't change that often and the data is not needed in any other page of the your application then that is a good use of **page-level** data and the page.value collection. 

You will almost never write back a page value. It is more likely you want the value you are updating to be made available to the entire application. This implies that you want to use the page.shared collection and not the page.value collection.

**Page-level** data is good mainly for things on the page that do not change and do not need to be saved and recalled later.

Values
------

    page.values()

The page.values() method returns the entire JSON object of **page-level** values from the [pagename].json file for parsing. If your page is named **ManageUers.hta** this is the **ManageUsers.json** file.

####Sample [pagename].json file

```javascript
{
  "items": {
    "userfoler": "C:\\Users\\[username]\\Documents\\",
    "username": "SaulWellingood",
    "downloadfolder": "C:\\Users\\[username]\\Downloads\\",
    "odbckeys": [
      "HKEY_LOCAL_MACHINE\\SOFTWARE\\ODBC\\ODBCINST.INI\\SQL Server\\Driver",
      "HKEY_LOCAL_MACHINE\\SOFTWARE\\ODBC\\ODBCINST.INI\\SQL Server Native Client 11.0\\Driver",
      "HKEY_LOCAL_MACHINE\\SOFTWARE\\ODBC\\ODBCINST.INI\\SQL Server Native Client 10.0\\Driver",
      "HKEY_LOCAL_MACHINE\\SOFTWARE\\WOW6432Node\\ODBC\\ODBCINST.INI\\SQL Server\\Driver",
      "HKEY_LOCAL_MACHINE\\SOFTWARE\\WOW6432Node\\ODBC\\ODBCINST.INI\\SQL Server Native Client 11.0\\Driver",
      "HKEY_LOCAL_MACHINE\\SOFTWARE\\WOW6432Node\\ODBC\\ODBCINST.INI\\SQL Server Native Client 10.0\\Driver"
    ]
  }
}

```

Note as shown in the file above all of the **page-level** variables must be contained in the the root objects "items" object.

This is not often the easiest choice. Using a *name* and optionally a *value* allows you to get and set data much faster as shown in the sample usages below. this object is often refereed to via the *self* of the viewmodel.

```javascript
var allpagevalues = self.page.values(); [test this] // not common

```

SetShared & GetShared
---------------------

    page.setshared(spec), page.getshared()

These methods are not intended for public use.

Shared
------

    page.shared()

The page.**shared**() method returns the entire JSON object of application-level values from the _pages_shared.json file in the /data folder for parsing. 

This is not often the easiest choice. Using a *name* and optionally a *value* allows you to get and set data much faster as shown in the sample usages below. this object is often refereed to via the *self* of the viewmodel.

```javascript

var ViewModel = function (oPage) {
    var self = this;

    self.page = oPage;

    self.allshared = self.page.shared(); // this is not the most common.
    self.currentuser = self.page.shared("loggedinuser"); // retrieving the logged in username
    self.page.shared("loggedinusername","XavierBreath"); // set the loggedinusername to XavierBreath

}
```

ParentFolder
------------ 

    page.parentfolder()

The page.**parentfolder**() method returns the name of the parent folderspec for the loaded page.

```javascript
var ViewModel = function (oPage) {
    var self = this;

    self.page = oPage;
    self.aboveme = self.page.parentfolder();

}
```

Include
-------

    page.include(url, id)

page.**include**() Includes HTML from other external files and applies it to the DOM Object Ids given. The *url* is relative to the page and the *id* is a known, id specified object somewhere in the DOM.

####Sample Use

```javascript

    var objPage = Scoot.page("ManagePending", false, "data");

    objPage.include("../header/header2.html", "#header");
    objPage.include("../footer/footer1.html", "#footer");

```

Load
----

    page.load(runafterincludesload)

Scoot.page.**load**() loads any **.include()** items you may or may nor have provided. Not every application has a header and footer (though most do). This makes sure that nothing happens with the page until every **include** you specified has loaded.

```html
<div id="header"></div>

<div class="container">

    <div class="row" >Content Here</div>

    <div id="footer"></div>

</div>
```

```javascript
...

var objPage = Scoot.page("ManagePending", false, "data");

objPage.include("../header/header2.html", "#header"); // applies to a DIV id=header
objPage.include("../footer/footer1.html", "#footer"); // applies to a DIV id=footer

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
