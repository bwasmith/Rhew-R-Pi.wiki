###Introduction
Opening files is just as you might think. Within our python scripts, it will be valuable to be able to read and write from files.

###General
Any file you will ever want to open will resemble this:

```
with open(_filename_, _open-mode_) as this\_file:
    this\_file.do_something()
```

- _filename_ is the location of the local file you want to access
- _open-mode_ will be either read, write or append
- this\_file is a variable to interact with our file

###Sample read/write
Here is a example you can try on in your interpretter

```
with open("asdf.txt", "w") as sample_file:
    sample_file.write("here is a sample file \n")
```

```
with open("asdf.txt", "r") as sample_file:
    file_contents = sample_file.read()
    print file_contents
``` 

In the first operation we write("w") a new file called "asdf.txt" with sample contents.

Afterward we open that file, read, and print the contents.

###Open-Modes
####"r"
Open file to be read

####"w"
Open file to only write. Regardless of whether the file exists, a new one will be created.

####"a"
Open a file to be appeneded to. Any further writes will be appended to the end of the file. 

####"r+"
Opens a file to both read and write. New writes written to beginning by default. To write to end, must change "file pointer" manually. 

