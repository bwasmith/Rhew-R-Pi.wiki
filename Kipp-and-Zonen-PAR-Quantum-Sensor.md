<img src="https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/Kippzonen_img.jpg" width="400">

A high accuracy PAR Quantum Sensor. Though, the sensor is not cheap (TODO: price estimate).

[Brochure](https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_Brochure_PQS1_PAR_Quantum_Sensor_V1303.pdf)

[Instruction Sheet](https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_InstructionSheet_PQS1_Quantum_Sensor_PAR_V1603.pdf)

###Calculating Irridance
Sunlight will hit the top component of the sensor and create a voltage difference between the Ground and Vout wires. This voltage linearly relates to the irridance present on the sensor. 

A voltage of 0 to 30mV will be produced. This correlates with the irridance given a simple formula.  
The sensitivity will be written on the physical device and on a calibration certificate.
 
<img src="https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_irridance_derivation.png" width="400">

###Interfacing with ADC
The voltage output can be a read by an Analog to Digital Converter to recreate the original signal. Given the original signal, calculating irridance is trivial. 


###Original Wiring with Datalogger:
<img src="https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_datalogger_wiring.jpg" width="500">

