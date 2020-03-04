# The ZXPeripheral class*

This class is the responsible of handling IO requests. Usually peripherals act as integrated IC's when they have complex functions, and the ZXPeripheral mimics this behavior.
Usually an IC with complex functions has a set of registers and by manipulating them you access to it's functionalities. That's what the ZXPeripheral class does.

The register system comprehends four register types: byte, integer and stream.

* A byte register is the most basic one and can hold a single byte. 
* An integer register holds four bytes that represent a 32 bit signed integer in little endian mode. 
* A stream register is a register with variable size that can hold up to 64 bytes.

Each register can be manipulated from the ZXShield and the speccy, to manipulate it from the ZXShield the framework implements many static functions for simplicity but you can also access to the underlying structures to do direct manipulation. From the spectrum side you can manipulate them through four IO ports:

* Port 241, control port.
   * Writing to this port enables a register
   * Reading from this port returns the enabled register characteristics
   * If no register is enabled reading from it will return 0xFF

* Port 243, size port
   * Writing to this port stablishes the size of the enabled register (only on stream registers)
   * Reading from this port will return the enabled register size
   * If no register is enabled reading from it will return 0xFF

* Port 245, data port
   * Writing to this port will change the value of the enabled register
   * Reading from this port will return the value of the enabled register
   * If no register is enabled reading from it will return 0xFF

* Port 247, application port
   * Reading or writing to this register will raise the corresponding callbacks if set
   * If no read callback is associated reading from it will return an undefined value
   * Using the application port does not require the usage of any register
