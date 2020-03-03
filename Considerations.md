# Considerations

The ZXShield allows you to interface to the "slow" Arduino, so you must keep in mind that it's slow, any program executed from the virtual ROM will run slower than from the speccy's memory so I would not use it for something like a game, but it works perfectly fine for storage and program injection: you can create a multipart game that loads from the virtual ROM into RAM and get the best of both worlds, loading a full snapshot from a flash is a matter of seconds, loading an image takes less than a second, so you can combine it to achieve a very lengthy game with full performance.

Also, you should not use simultaneously the ROM and the peripheral mode. You can create a device that has both, it works, but do not call the peripheral from inside the ROM program, the arduino will choke with so many interrupts and the result will be unexpected.

As a final consideration you should know that the ZXShield uses many of the Aruino IO's, it's required in order to achieve a reasonable speed. In the hardware project folder you can find a file named "PINOUT MAPPING.txt" where all the pins are described.