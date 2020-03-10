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

### The modes

The MIDI device exposes two modes, being it controller through R16.

Before doing anything you must choose a device mode, this will change the register configurations and reset the device.

In mode 0 the command registers will be fixed to 4 bytes length and each one will be able to hold a MIDI command. The MIDI device will process asynchronously these commands and the operation does not guarantee the sequentiality of execution (not FIFO).

Whenever a command is loaded on a register this will become locked and released only after it's execution or upon a device reset, so you can check if a command has been issued by checking the register's length and if it's 0xFA then the command still hasn't been executed.

You can load up to 16 commands simultaneously, one on each command register. 

The commands have this structure unless specified:

``` 
| byte0 | byte1 | byte2 | byte3 |
---------------------------------
| Cmd   | Chan  | Param1| Param2|
```

If a command does not need Param2 you must write it as 0x00. If you need more info about each message check the MIDI protocol description: https://www.midi.org/specifications-old/item/table-1-summary-of-midi-message

Available commands:

* CMD0, NoteOn, Param1 = note, Param2 = velocity
* CMD1, NoteOff, Param1 = note, Param2 = velocity
* CMD2, Aftertouch, Param1 = note, Param2 = touch
* CMD3, PatchChange, Param1 = patch
* CMD4, Pressure, Param1 = pressure
* CMD5, Pitch, Param1 = value LSB, Param2 = value MSB
* CMD6, ModulationController, Param1 = controller value
* CMD7, VolumeController, Param1 = controller value
* CMD8, BreathController, Param1 = controller value
* CMD9, PanController, Param1 = controller value
* CMD10, ExpressionController, Param1 = controller value
* CMD11, PortamentoController, Param1 = controller value
* CMD12, SustainedController, Param1 = controller value
* CMD13, ResonanceController, Param1 = controller value
* CMD14, OtherController, Param1 = controller ID, Param2 = controller value
* CMD15, Volume, byte0 = 0x0F, byte1 = volume left, byte2 = volume right, byte3 = 0x00, expressed in db's (check the VS1503b datasheet for more info)
* CMD16, EarSpace control, byte0 = 0x10, byte1 = on/off(0/1), byte2 = 0x00, byte3 = 0x00 (check the VS1503b datasheet for more info)
