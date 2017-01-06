#Included String Functions

##Introduction

The Scoot included string functions are **pad**, **left** and **right**. The only reason they exist
is because javascript does not provide them and writing the same code over and over
is a waste of time. They are automatically included but they do not have to be used.

Pad
---

    Scoot.pad(text, char, length, direction)

Scoot.**pad**() adds the specified *char* to the *text* from the *direction* until it reaches the *length*. 

####Sample Usage

```Javascript

var today = new Date();
var month = today.getMonth() + 1; // month is zero based.

// left is the default direction. 
var str2digits = Scoot.pad(month,'0',2); // = "02"
var str5right = Scoot.pad("DOC",'0',5, 'right'); = "DOC00000"

```

Left
----

	Scoot.left(str, n)

Scoot.**left**() returns *n* characters starting from the left of the string *str*.

####Sample Usage

```Javascript

var filepsec = "The Quick Brown Fox ...";
var fileext = Scoot.left(filepsec, 3); // = "The"

```

Right
-----

	Scoot.right(str, n)

Scoot.**right**() returns *n* characters starting from the right of the string *str*.

####Sample Usage

```Javascript

var filepsec = "c:\\users\\[username]\\financial.pdf";
var fileext = Scoot.right(filepsec, 4); // = ".pdf"

```