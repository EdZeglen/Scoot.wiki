#Scoot.time

Introduction
------------

The Scoot.time object is an optional extra (it is not included or required) that provides standard methods for working with **time** related data.

Parse
------

    Scoot.time.parse(timestring)

Scoot.time.**parse**() method is used to retrieve an object containing the hours (hh) and minutes (mm) of the timestring provided. 

####Sample Usage
```javascript

var time1 = "12:15pm";
var timeObj = Scoot.time.parse(time1);

alert("Hours = " + timeObj.hh); // 12
alert("Minutes = " + timeObj.mm); // 15

```

Diff
---------

    Scoot.time.diff(start, end)

Scoot.time.**diff**() is used to determine the interval between the two times provided (*start* and *end*). Note start and end are **times** only without any date. For example *start* can be "7:15AM" and *end* can be "12:30PM" and the difference will be 5:15 (as hh = 5 and mm = 25 and ss = 0 and msec = 00). If you divide the mm of 15 (mm / 60) you can get 5.15 hours using quarter hour time intervals. 

####Sample Usage
```javascript

// i need to test this.

var starttime = "7:00 am";
var endtime = "9:30 am";

var st = Scoot.time.parse(entry.starttime);
var en = Scoot.time.parse(entry.endtime);

var ho = Scoot.time.diff(st, en);
var hoursFloat = ho.hh + (ho.mm / 60);

alert(hoursFloat); // = 2.5

```
