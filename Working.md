# Steps to Getting Started: 

### 1. Preparing the sensor: 
To connect the muscle sensor to the breadboard for interfacing we need some wires. This task is performed by using 3 jumper wires. Once you solder the wires in place creating a good connection your MyoWare is ready to be used. 

### 2. Circuit: 
![](https://cdn-learn.adafruit.com/assets/assets/000/030/013/original/biometric_MyoWareMuscleSensor_circuit1.jpg?1453780229)

### 3. Placing Electrodes: 
The position and orientation of the muscle sensor electrodes has a vast effect on the strength of the signal. The electrodes should be placed in the middle of the muscle body and should be aligned with the orientation of the muscle fibers. Placing the sensor in other locations will reduce the strength and quality of the sensor’s signal due to a reduction of the number of motor units measured.

![](https://cdn-learn.adafruit.com/assets/assets/000/030/092/original/biometric_MyoWareMuscleSensor_EMG8.jpg?1453834931)

### 4. Understanding the code: 
We know this sensor provides analog signal that can be read by the analog input of our microcontroller. We use the AnalogRead function to measure the values and print them in a loop. 

