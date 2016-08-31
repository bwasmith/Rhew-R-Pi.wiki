#Connecting to ADC with Raspi

To collect information from sensors, [analog](https://learn.sparkfun.com/tutorials/analog-vs-digital) measurements need to be made.

The Raspberry Pi does not come with analog read capabilities by default, so an additional device is required. Here we are using Adafruit's [ADS1115 16bit ADC](https://www.adafruit.com/product/1085)

The idea is that the Raspberry Pi can use it's pins to communicate with other devices. So when there is something the Pi cannot do, an additional device can perform it. Then we just need to establish communication.

Like the RTC, the ADS1115 and Raspberry Pi will communicate via the I2C(inter-integrated circuit) protocol.

##Using the ADS1x15

[This ADS1x15 setup link](https://learn.adafruit.com/adafruit-4-channel-adc-breakouts/assembly-and-wiring) will help you assemble the ADC chip. 

Adafruit has [this excellent tutorial](https://learn.adafruit.com/raspberry-pi-analog-to-digital-converters/ads1015-slash-ads1115) for getting started with their device.

##Adding ADC to our datalogger

