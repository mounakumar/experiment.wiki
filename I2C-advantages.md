## Advantages of using I2C

* Has a low pin/signal count even with numerous devices on the bus.

* Flexible, as it supports multi-master and multi slave communication.

* Simple as it only uses 2 bidirectional wires to establish communication among multiple devices.

* Adaptable as it can adapt to the needs of various slave devices.

## Advantages of using I2C over SPI

* I2C is half duplex communication and SPI is full duplex communication.

* I2C supports multi master and multi slave and SPI supports single master.

* I2C is a two wire protocol and SPI is a four wire protocol.

* I2C supports clock stretching and SPI does not have clock stretching.

## Disadvantages of using I2C

* Slower speed as it requires pull-up resistors rather than push-pull resistors used by SPI.  It also has an open-drain design = limited speed.

* Requires more space as the resistors consume valuable PCB real estate.

* May become complex as the number of devices increases.