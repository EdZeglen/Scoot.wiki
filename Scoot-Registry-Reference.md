#Scoot.registry

Introduction
------------

The Scoot.registry object provides standard methods for accessing the windows registry (of the local machine) in a **read-only** mode. It will **not** allow you to write keys back (or update) the local machines registry in any way. 

This is not a limitation of Scoot or its code, but what can only describe as a barrier from Microsoft brought up to protect the local machine from registry hacks. I only discovered this by trying over and over again to save a new key to the registry. I would get no errors but no keys were created. Therefore I removed the *savekey* function from this Scoot extra. 

It is still very effective, however, at determining if a keys **exists** and **reading** its contents which is all most Scoot apps will ever need to do.

This was created to work in conjunction with the **Scoot.odbc** object but can work on it own and was therefore made into its own Scoot object.

GetKey
------

    Scoot.registry().getkey(path, default)

Scoot.registry().**getkey**() is used to retrieve registry key values from the local system.

####Sample Usage
```javascript

// i have to test and write this javascript code example

```

KeyExists
---------

    Scoot.registry().keyexists(path, default)

Scoot.registry().**keyexists**() is used to determine if a registry key exists.

####Sample Usage
```javascript

var reg = Scoot.registry;
var regpath = "HKEY_LOCAL_MACHINE\\SOFTWARE\\ODBC\\ODBCINST.INI\\SQL Server Native Client 11.0\\Driver"; 
if (reg.keyexists(regpath)) {
    // you know that the SQL 11 client driver is installed.
    ...
}

```
