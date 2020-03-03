# The peripheral mode

The first mode that ZXShield implements is the peripheral mode. If you know the Z80 then you know that it has two sepparate spaces, the memory space and the IO space. The peripheral mode works in the IO space.

If not then I will explain it a bit here. The Z80 distinguishes between two types of requests, requests to memory and requests to peripherals. The peripherals are mapped to 256* IO addresses called "ports" and in each one of these addresses a peripheral can exchange information with the CPU.

*: It can map up to 65536 IO addresses but it's an indirect mode, you can add a byte value to the Z80's register B and it will be placed in the high byte of the address bus and the port specified in the C register is placed on the lower byte of the address bus. It gives an effective range of 65536 IO addresses but the philosophy of the Z80 is that the lower byte of the address specifies a port and the higher byte is custom used by the peripheral.

## IO ports

In peripheral mode the ZXShield decodes four IO ports: 241, 243, 245 and 247. I have checked as many peripherals to avoid collision with those but as there are many hardware in the wild I don't discard an incompatibility.

To access the peripheral from the speccy you will use the IN and OUT functions (in Basic or in assembler), IN to read data from it and OUT to write data to it.

You can use the four ports as you wish, but the peripheral framework has a concrete use for these:

* The port 241 is used to enable a register and get info about it
* The port 243 is used to get and set the length of a register
* The port 245 is used to read and write a register
* The port 247 is used to answer custom requests

## The register system

So, what are those afore mentioned "registers"? Well, if you know a bit about hardware then you will understand this very fast, the idea is to emulate a custom IC, you have registers that can read and write and those are what enables/disables functions and execute them.

If you want more info about how to use the peripheral mode then the next step is to read the framework's documentation, else you can continue with the ROM mode.