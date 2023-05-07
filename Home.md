### Integrantes:
* Daniel Antonio Torres Castillo 
* Victor Angel Araque Rangel


### Workshop # 6

## INSTRUCCIONES

1. Implement a 2-layer controller with the following requirements:

* A master-slave configuration connected via I2C.
* The slave periodically sends temperature data, captured by the TMP36 sensor, to the master (e.g., every 1 sec).
* The master triggers a led actuator if the temperate is above 30°C.

2. Publish current temperature and  alerts on a dashboard deployed in ThingSpeak. Also, ensure that the dashboard is capable of displaying historical data (temperature).

3. Hand in a well-documented report in Bitbucket (Activity diagram, code documentation, testing) and a 5min Video (Real-Hardware).
