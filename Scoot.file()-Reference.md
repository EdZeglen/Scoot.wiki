#Scoot.file()

Introduction
------------

The Scoot.file() object provides standard methods for working with and accessing local files. For reference through this document a valid *filespec* is a complete path including the filename and the file extension. 

Load
----

    Scoot.file().load(filespec, into, spliton)

Scoot.file().**load**() is used to open and read the contents of text files. If only the *filespec* is provided the text of the file is returned. Optionally *into* and *spliton* may be also provided and if so, the text is loaded, split on the character provided and added to the *into* array.

####Sample Usage
```javascript
var filespec = "c:\\users\\[username]\\myfile.json";
var myjson = Scoot.file().load(filespec); // just get the file text.
var jsonobj = JSON.parse(myjson);

var filelines = [];
// split on \r\n (crlf) and load the array with lines from the file.
Scoot.file().load(filespec, filelines,'\r\n'); 
```

Rename
------

    Scoot.file().rename(filespec, newfilename)

Scoot.file().**rename**() is used to rename files. The parameter *newfilename* is only the files name, not including the path information.
####Sample Usage
```javascript
var filespec = "c:\\users\\[username]\\myfile.json";
Scoot.file().rename(filespec, "myfile2.json");
```

Copy
----

    Scoot.file().copy(source, destination, overwrite)

Scoot.file().**copy**() copies a file with optional overwrite. The *source* and the *destination* are complete *filespec*s (as described above) and the *overwrite* parameter is boolean.

Exists
------

    Scoot.file().exists(filespec)

Scoot.file().**exists**() returns boolean on wether or not the *filespec* exists.

Delete
------

    Scoot.file().delete(filespec)

Scoot.file().**delete**() deletes the file in *filespec*. In the example we use the exists method to determine if the file exists before deleting it.

####Sample Usage
```javascript
var filespec = "c:\\users\\[username]\\myfile.txt";
if (Scoot.file().exists(filespec)) {
    Scoot.file().delete(filespec);
} else {
    alert(filespec + ' does not exist.');
}
```

Save
----

    Scoot.file().save(filespec, text) 

Scoot.file().**save**() saves the *text* to the provided *filespec*.

####Sample Usage
```javascript
// saving a line of text to a file
var filespec = "c:\\users\\[username]\\myfile.txt";
var mytext = "this is a new text file";
Scoot.file().save(filespec, mytext);

// saving an object as JSON to a .json file.
filespec = "c:\\users\\[username]\\myfile.json";
Scoot.file().save(filespec, JSON.stringify(myobj));
```

Shell
-----

    Scoot.file().shell(filespec, cmdargs, windowstyle, waitonreturn)

Scoot.file().**shell**() opens another application or spawns a process. This is equivalent to wScript.Shell. The *filespec* and *cmdargs* are required, while the *windowstyle* (an integer) and *waitonreturn* (boolean) are optional. The full list of windowstyles can be found here https://msdn.microsoft.com/en-us/library/d5fk67ky(VS.85).aspx

####Sample Usage(s)
```javascript
var notepad = "C:\\windows\\system32\\notepad.exe";
var filespec = "c:\\users\\[username]\\myfile.json";
Scoot.file().shell(notepad, filespec); // opens the file in notepad.
```