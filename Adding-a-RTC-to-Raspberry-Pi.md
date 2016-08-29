A RTC, or "Real Time Clock", will be used to keep track of time for our datalogger. 

##Overview
When a Raspberry Pi turns on, it asks the internet what the local time is. If there is no internet connection, it will fall back to a default time. 

Because we wish to start up the Raspberry Pi out in the field, it is necessary to keep a module responsible for tracking time. We will use Adafruits breakout board for the [DS1307](https://www.adafruit.com/product/264). It works just as the clock in your watch does. 

This chip will communicate with our raspberry Pi via a communication protocol called I2C (_"i squared c"_). 

###Setting up I2C

Please follow [these instructions](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c) to set up the Pi for I2C.

###Connecting the RTC

With I2C configured for our Pi, we connect the RTC. Refer to Adafruit's [wiring instructions](https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/wiring-the-rtc)

As of August 2016, DO NOT follow the instructions to "Set RTC Time". Instead, please refer to AB Electronics' [RTC Pi on a Raspberry Pi Raspbian Jessie](https://www.abelectronics.co.uk/kb/article/30/rtc-pi-on-a-raspberry-pi-raspbian-jessie). 

###Testing the RTC
After this is said and done, you should be able to test to see that your RTC works correctly.

Disconnect from the internet, reboot the pi, see if the time was set!

If your Pi connects to the internet automatically, run 
```
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```
To change the name of your wifi temporarily so it does not connect. 

If the time shows up correctly without the internet, you have successfully added the RTC to your Raspberrry!
