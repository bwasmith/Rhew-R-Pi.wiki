<img src="https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/Kippzonen_img.jpg" width="400">

A high accuracy PAR Quantum Sensor. Though, the sensor is not cheap ($600+).

[Brochure](https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_Brochure_PQS1_PAR_Quantum_Sensor_V1303.pdf)

[Instruction Sheet](https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_InstructionSheet_PQS1_Quantum_Sensor_PAR_V1603.pdf)

##Calculating Irridance
Sunlight will hit the top component of the sensor and create a voltage difference between the Ground and Vout wires. This voltage linearly relates to the irridance present on the sensor. 

A voltage of 0 to 30mV will be produced. This correlates with the irridance given a simple formula.

Sensitivity is written on the physical device and on a calibration certificate.
 
<img src="https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_irridance_derivation.png" width="400">

##Interfacing with ADC
The voltage output can be a read by an Analog to Digital Converter to recreate the original signal. Given the original signal, calculating irridance is straightforward.

##Connecting to Our Datalogger
Given that you have completed [section 6](https://github.com/bwasmith/Rhew-R-Pi/wiki/Connecting-to-ADC-with-Raspi) of the "Setup" series, connecting to the datalogger is possible.

###Wiring
This Quantum sensor can be connected to the Pi and the original PAR datalogger. By doing so, we can see that our datalogger reads correctly. This is recommended for initial testing and is assumed for these connection instructions.  

The PAR sensor should have 3 wires: a positive(red), a clear(ground), and a green(negative). 

Connect the PAR's ground(clear) and negative(green) wire to the ground of the Raspberry Pi. Connect the positive(red) to the ADC chip's A0. 

###Testing and Scripting
Testing can be done where sunlight and  wifi are present. [SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/) to the Raspberry Pi to access it remotely. Without wifi, it would be best to bring an hdmi screen, mouse, and keyboard. 

First, we test to see that we are getting a small voltage output from our ADC. Run once again the Adafruit_Python_ADS1x15 ```simpletest.py``` ([this one](https://github.com/adafruit/Adafruit_Python_ADS1x15/blob/master/examples/simpletest.py) and should be located on your Pi from earlier steps).
- You should see a readout from A0 to confirm you have wired correctly

Now, we want to add PAR irridance to our sensorlist. First we include the new variables.

```
PAR_SENSITIVITY = 0.00000457
PAR_ADC_PIN = 0 #pin A0
```

Add the new header to our header list: ```"PAR irridance"```

And add the sensor reading to the main loop. Note that the calculation is the same irridance formula listed above.

```
    #sensor3
    par_output = adc.read_adc(PAR_ADC_PIN, adc_gain)
    par_millivolts = steps_to_millivolts(par_output, 4.096, adc_gain, math.pow(2,15))
    irridance = par_millivolts / PAR_SENSITIVITY
    new_log.append("{:0.2f}".format(irridance))
```

Please reference ```par_dht_pot_datalogger.py```([here](https://github.com/bwasmith/Rhew-R-Pi/blob/master/par_dht_pot_datalogger.py)) if you are having trouble.


##Original Wiring with Datalogger:
<img src="https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_datalogger_wiring.jpg" width="500">

