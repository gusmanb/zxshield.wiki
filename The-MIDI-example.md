# The MIDI example

The latest and one of the best examples to show what ZXShield can achieve is the MIDI example. With this you can add real-time MIDI processing capabilities to your ZXSpectrum!

It's assembly is very easy and it's accessed using the register system. It implements two intefaces, a MIDI interface and a "partiture" interface. In interface mode (mode 0) you can issue MIDI commands directly to the processor, in partiture mode (mode 1) a simple but powerful syntax very simmilar to the one used with the "play" command will allow you to compose complex songs without wasting CPU resources.

## The hardware

The example is based on a VS1503b module. There are plenty of them, you can get the Adafruit one or get a cheaper one in Aliexpress, but ensure it has the VS1503b chip as some of these are sold with the VS1003b instead and that chip lacks the MIDI capabilities.

The connection diagram is very simple:

![Module connection](https://raw.githubusercontent.com/gusmanb/zxshield/master/midi_schema.png)

Once you have everything connected and uploaded the firmware to the Arduino, the next time you reboot it you must ear a "ta-da" welcome sound, this will mean that everything is connected ok.

## The software

The MIDI device is implemented as a peripheral using the register system.

### The registers

* R0 to R15: command buffers
* R16      : Mode register
* R17      : BPM register (tempo)
* R18      : Mode 1 last error
* R19      : Mode 1 current register

