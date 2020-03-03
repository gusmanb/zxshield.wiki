# The ROM mode

The second mode that the ZXShield implements is the ROM mode. In this mode the ZXShield disables the ZX Spectrum's internal ROM and answers to any memory request between 0 and 16383.

In this mode you can receive and answer to read and write requests, not only read requests, so it can act also as RAM. I called it ROM mode because it replaces the ROM, not because it may only act as read-only memory.

The ZXShield is compatible with the 16/48k machines and also with the 128k ones, but you must select the correct one with the jumpers on the board as the 128k machines change the disable pins and has two different ROM's.

If you want more info on how to implement the ROM mode then it's the time to check the framework's documentation, else you can continue with the additional functions that ZXShield has.