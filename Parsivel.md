# Debug serial connection

Stop the disdrodlv2.service: `systemctl stop disdrodlv2.service`

Using a terminal mutiplexer (ie tmux), in:
* screen 1: follow the output of `/dev/ttyUSB0`: `tail -f /dev/ttyUSB0`
* screen 2: send command to Output all measurement values: `echo -en 'CS/PA\r' >  /dev/ttyUSB0`
* screen 2: individual measurements:
    * PCB temperature: `echo -en 'CS/R/26\r' > /dev/ttyUSB0`
    * right Sensor temperature `echo -en 'CS/R/27\r' > /dev/ttyUSB0`
    * Absolute Rain amount `echo -en 'CS/R/24\r' > /dev/ttyUSB0`
 

# Documentation
* [Parsivel-2_with_heating.pdf](https://ruisdael-wiki.citg.tudelft.nl/images/9/9f/Parsivel-2_with_heating.pdf)


# Reset Parsivel

`echo -en 'CS/Z/1\r' > /dev/ttyUSB0`
 