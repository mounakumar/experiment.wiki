## Advantages of using I2C

* Has a low pin/signal count even with numerous devices on the bus.

* Flexible, as it supports multi-master and multi slave communication.

* Simple as it only uses 2 bidirectional wires to establish communication among multiple devices.

* Adaptable as it can adapt to the needs of various slave devices.


## Disadvantages of using I2C

* Slower speed as it requires pull-up resistors rather than push-pull resistors used by SPI.  It also has an open-drain design = limited speed.

* Requires more space as the resistors consume valuable PCB real estate.

* May become complex as the number of devices increases.