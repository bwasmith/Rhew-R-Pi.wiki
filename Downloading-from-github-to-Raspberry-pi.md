# Getting relevant files from github to Raspberry pi

Note: you have already completed the chapters (3, 4, 6) on DHT to install the following libraries on your raspberry pi:
    Adafruit DHT
    Adafruit_ADS1x15
which will be on your home directory /home/pi

1.  Create a folder on your raspberry pi, by opening up a terminal and type:  
   mkdir newdocuments
   cd newdocuments
   git clone https://github.com/bwasmith/Rhew-R-Pi
       (THIS CLONES THE FOLDER Rhew-R-Pi)
   ls 
   cd Rhew-R-Pi
   ls

Now you have a folder with all the raspberry pi files.  

2. Type the following in
     vim final_datalogger.py 
     sudo python final_datalogger
 
Now datalogging : it puts them into the pi/Documents/env_datalogs

