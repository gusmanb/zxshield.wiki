# Welcome to the ZXShield Wiki!

If you are here then I assume you have a ZX Spectrum and you like or want to tinker with it. If that's the case then you are in the right place.

## What the heck is the ZX Shield?

**Resumed**: ZXShield is a device that aims to simplify tinkering with the ZX Spectrum 8 bit computers using an Arduino Mega as it's core.

**Extended**: I have been around the speccy for more than 30 years and always wanted to create devices for it. Back in the day you would need to use expensive IC's like RAM, EPROM's, custom IC's and a good bunch of logic IC's. Nowadays nearly every single device for it is created using FPGA's, something that isn't available to everyone as it means that you need to learn Verilog, know the hardware specs, adapt voltages and is a pain in the ass.

Luckily for tinkers there is a very open and well documented platform as it's the Arduino ecosystem: easy to use, cheap and versatile. So, what if we could use this platform to create devices for our speccys?
Well, that's what the ZXShield does, it interfaces an Arduino Mega with the speccy and eases the development with it's software framework.

## How does it works?

Ok, so, where is the difficulty on interfacing an Arduino to the speccy? Why would I need to use an interface to connect the Arduino to it? In a single word: speed.

Even if the Z80 is a processor created more than 40 years ago it is too fast for the Arduino, the Z80 processes a memory or IO request in less than 400ns in the speccy (in other platforms even faster) and the ATMega is unable to catch that speed with an interrupt, even using a poll strategy the only thing that would be able to do is return a value and that's not very useful.

The developers of the Z80 knew that it would be required to interface it's processor to slower systems, so they added a very useful control line: Wait. As you can imagine by it's name when you signal that control line the CPU enters a wait mode until it's released allowing for those slower devices to answer properly.

And that's where the ZXShield comes into play, it retains the Z80 processor and signals the Arduino so it has enough time to process these requests.

## What can I do with it?

The ZXShield design has in mind two goals, to interface the speccy with the outer world and to inject programs in it.
For these goals two modes have been developed: peripheral mode and ROM mode.

In peripheral mode the ZXShield decodes four IO addresses and in ROM mode it decodes the first 16Kb of memory space. What you do with these capabilities is on your own, but belive me, it's extremely flexible. If you want to have a better idea of what can be achieved then check the examples documentation, or if you want to get more technical info you can continue reading this wiki.

If you got to this point then I assume you are interested, so get one and have fun!

**Hope you enjoy it!**