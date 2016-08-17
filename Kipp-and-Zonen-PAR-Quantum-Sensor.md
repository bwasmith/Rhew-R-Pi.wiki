Kipp and Zonen makes a highly accurate PAR Quantum Sensor. Though, the sensor is not cheap (TODO: price estimate).

####Workings
Sunlight will hit the top component of the sensor and create a voltage difference between the Ground and Vout wires. This voltage linearly relates to the irridance present on the sensor. 

A voltage of 0 to 30mV will be produced. This correlates with the irridance given a simple formula:
[[https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_irridance_derivation.png]]

The sensitivity should be written on the physical device and on a calibration certificate. 

####Interfacing with ADC
The voltage output can be a read by an Analog to Digital Converter to recreate the original signal. Given the original signal, calculating irridance is trivial. 

[Brochure](https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_Brochure_PQS1_PAR_Quantum_Sensor_V1303.pdf)

[Instruction Sheet](https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_InstructionSheet_PQS1_Quantum_Sensor_PAR_V1603.pdf)

####Original Wiring with Datalogger:
[[https://github.com/bwasmith/Rhew-R-Pi/blob/master/environmental_sensors/KippZonen_datalogger_wiring.jpg]]
