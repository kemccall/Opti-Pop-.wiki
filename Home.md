# Welcome to the Opti-Pop- wiki!


## Process

1.	The Opti-Pop! will be mounted to the wall directly behind the popcorn kettle. It will be a small removeable device mounted in such a manner as to not damage the wall (Velcro?).
2.	The IR sensor senses the temperature as it begins to rise. The popcorn begins to pop at about 450°F. 
3.	The Arduino (? TBD) records the peak (highest) temperature. 
4.	When the kettle is turned off, the temperature begins to decrease. The Arduino compares this decreasing temperature to the previously recorded highest temperature. 
5.	When the temperature decreases to approximately 350°F (TBD) it is apparent that popping has stopped. An alert is sent (Tweet, WiFi, SMS text?  TBD) indicating freshly popped popcorn is available.

This allows people to know when the optimum time to obtain popcorn has arrived!

These plans provide a good starting point:
http://bildr.org/2011/02/mlx90614-arduino/

##Required hardware

* Arduino (Qty 1)
* MLX90614 IR sensor (Qty 1, I’ve ordered from Mouser)
* 4.7 kΩ resistor (Qty 2)
* 0.1 µf capacitor (Qty 1)
* 3V DC power source (battery)
* Enclosure (need 3D print design)
