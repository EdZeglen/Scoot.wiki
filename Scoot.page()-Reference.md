#Scoot.page()

[this document is under review and not considered working or reliable at this time]

Introduction
------------

When building a Scoot application it is often best to think of each .HTA file (and Scoot.**page**() object there-in) as a controller of one aspect of your application. For instance, you might have a /Pages/**ManageUsers**.hta for managing user accounts, a /Pages/**ManageReports**.hta for managing reports and a /Pages/**ManageSettings**.hta for managing application settings all under one /InventoyApp1.hta root document. 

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


The Scoot.**page**() object contains methods for locally scoped and application scoped variables (the ones that cross pages).

Persisting Data
---------------

Like any desktop application the one you are building with Scoot will need to maintain **page-level** and **application-level** data across pages. Concepts and Methods in the Scoot.**page((() object allow these values to be updated and persisted.

In Scoot there are two basic scopes for persisting data. Either the data is page-specific or the data is application-specific. These will be referred to as page-level or application-level throughout this document and all of the Scoot documentation.

Page-Level Data
---------------
link here

Application-Level Data
----------------------
link here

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

Include & Load
--------------

    page.include(url, id)

The page.**include**() method includes HTML from external files and applies it to the DOM Object Ids given. The *url* is relative to the page and the *id* is a known id specified object somewhere in the DOM.

    page.load(runafterincludesload)

The .page.**load**() method loads any **.include()** items you may or may nor have provided. The *runafterincludesload* parameter is the name of a function to execute when all of the includes have loaded.

The load method makes sure that nothing happens with the page until every **include** you specified has loaded. The code that follows is a typical scenario where you do not want to bind the Knock Out viewmodel until all of the includes have loaded. This is key to ensuring that all DOM objects and there Ids area available for binding to.

Note: Not every Scoot application will have a header and footer as shown here (though most do). 

####Sample Use

```html
<div id="header"></div>

<div class="container">

    <div class="row" >Content Here</div>

    <div id="footer"></div>

</div>
```

```javascript

var objPage = Scoot.page("ManagePending", false, "data");

// Relative URL to the header2.html file and the name of the div to bind it to.
objPage.include("../header/header2.html", "#header");

// Relative URL to the footer1.html file and the name of the div to bind it to.
objPage.include("../footer/footer1.html", "#footer");

...
function BindToPage() {
    var vm = new ViewModel(objPage);
    ko.applyBindings(vm);
    vm.Init();
}

$(document).ready(function () {
    objPage.load(BindToPage);
});

```
