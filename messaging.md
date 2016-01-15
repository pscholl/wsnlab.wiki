# Messaging

 There are several option for implenting this on Contiki. The latest one is Message Queue Telemetry Transport (MQTT). There is an example implementation for Contiki [^2], and on Linux you can use Mosquitto [^4]. For the less fancy ones, there is also the option of doing "simple" struct packing [^5], which does not require any additional software.

# Material

[1]: https://de.wikipedia.org/wiki/MQ_Telemetry_Transport
[2]: https://github.com/esar/contiki-mqtt
[3]: http://dennisseidel.de/mqtt-eine-einfuhrung/
[4]: http://mosquitto.org/
[5]: http://www.catb.org/esr/structure-packing/
