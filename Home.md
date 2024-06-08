## Power online reporting service

The idea is to have a ESP8266 which reports its online status to the server while it is powered. If there is no reports from the device, it is assumed the power line is down.

![image](https://github.com/kuzjka/power-online/assets/1489303/14902d6a-a96e-4fad-a5b9-ff9d3bcaa63a)

The device sends POST requests with its ID. Server software retains timestamp of the latest report and if no reports were received in a reasonable amount of time - it is assumed that power line is down.

The interface between Android App and the server is to be discussed. [Google Cloud Messaging](https://firebase.google.com/docs/cloud-messaging) may be an option.

[[Initial prototype system design|Server app design v0.1]]


### Entity model (future versions)

App should store information on power sensor device, its human-readable label, status and last report timestamp

![pwr_sensor_entity_model](https://github.com/kuzjka/lighthouse-community/assets/1489303/bbd0e384-e60e-4d3d-a9cb-afce08dab3f2)
