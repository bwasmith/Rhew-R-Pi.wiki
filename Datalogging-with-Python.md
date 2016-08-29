##Overview
Now that we have a sensor and our time established, now we have the tools necessary to start writing sensor log files. To accomplish this, we will need to know how to get the time inside a python script and then write our information to a .csv file. 

##Getting the time with Python
Now that our Raspberry Pi knows the time without the internet, we can use the python library [datetime](https://docs.python.org/2/library/datetime.html) to get the current time of the day.

If you have not already acquainted yourself with the Python interpretter, see [Getting acquainted with the Python interpetter](https://github.com/bwasmith/Rhew-R-Pi/wiki/Getting-acquainted-with-the-Python-interpretter).

```
>>> from datetime import datetime
>>> datetime.now()
~ ~ ~
>>> datetime.now().date()
~ ~ ~
>>> datetime.now().strftime("%Y_%m_%d")
~ ~ ~
```

##Python CSV writer

