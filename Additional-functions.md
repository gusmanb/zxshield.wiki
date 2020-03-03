# Additional functions

In order to allow to do anything you want with the Spectrum the ZXShield has other support functions:

* Reset the Z80 CPU
* Raise an INT
* Raise a NMI


## Reset the Z80 CPU

This is always useful to be able to reset the Z80 so the ZXShields allows you to do it. As a side note, you will need to reset the CPU at least once when you have finished configuring your device.

## Raise an INT

Other useful function is to raise a NMI, this can be used to signal a program about events, you can combine this with the peripheral mode to create asynchronous operations.

## Raise an NMI

This is a basic function for the ROM implementation. The most common use of the ROM is to replace the speccy's rom on the fly and immediately execute a program from it. In order to do that the NMI is the key component. When a NMI is raised the CPU stops executing code and jumps to the address 0x0038. As this address is in the ROM space it will allow you to start executing your own routines efectively injecting this inbetween any program's execution.
