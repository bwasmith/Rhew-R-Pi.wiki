##Overview
With a sensor and our time established, we have the groundwork necessary to start writing sensor log files. For this, we need to get the time inside a python script and then write our information to a .csv file. 

##Getting the time with Python
Our Raspberry Pi now knows the time without the internet, and we can use the python library [datetime](https://docs.python.org/2/library/datetime.html) to get the current time of the day.

If you have not already acquainted yourself with the Python interpreter, see [Getting acquainted with the Python interpreter](https://github.com/bwasmith/Rhew-R-Pi/wiki/Getting-acquainted-with-the-Python-interpretter).

```
>>> from datetime import datetime
>>> datetime.now()
~ ~ ~
>>> datetime.now().date()
~ ~ ~
>>> datetime.now().strftime("%Y_%m_%d")
~ ~ ~
```

Datetime will pull the local date from the computer, and store it as a "python object". From there, the various date fields (i.e. month, day of the week) can be accessed. 

_Strftime_ is short for "string format time" and is very commonly used amongst programming languages. It is not important to learn specific syntax, but Google, Stack Overflow, or the [documentation](https://docs.python.org/2/library/datetime.html#strftime-strptime-behavior) will be very helpful to find a particular format. 

##Python CSV writer

##
