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

## The modes

The MIDI device exposes two modes, being it controller through R16.

Before doing anything you must choose a device mode, this will change the register configurations and reset the device.

### Mode 0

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

### Mode 1

In mode 1 the command registers are 16 stream registers that can hold up to 64 bytes. The MIDI device will process sequentially each one of these and will stop when it finds an empty one until it has been filled. You can fill the 16 registers without waiting for these to be consumed, in this way you can precharge these buffers and consume the less posible CPU for audio processing. When a buffer is filled the device will lock it until it has been consumed so you can check it's length to verify if you can write to it.

A pseudo-code for a game would look like this:

    Set-up level
    Preload 16 registers
    Start level
    ....
    Main loop
    ...
       On each second
         Check if next register is empty
         If empty fill register and increment next register ID
         If next register ID == 16 then next registerID = 0
       End
    ...
    End loop

You must enter full commands on the registers, never split a multi-byte command between two or more registers. In order to achieve this you can resize the registers' sizes and match your needs.

The device will try to execute as many as possible commands in parallel only pausing the processing when a channel is found to be busy. Only NoteOn commands put a channel in busy state and will return automatically to idle after the note period has taken place.

Per example, look at this sequence:

    M00aM01AM02#aM00bM01BM02#b

There are two commands in it: play note and change channel. MXX is the change channel command and (a-gA-G) command are "NoteOn" commands.

What will execute the device and why? 
First it will find that it must change to channel 0, then play the note "a" on the current channel. As the channel isn't doing nothing it will start the note and continue parsing. 
Then the same is found for channel 1 and channel 2, none of them are busy so the parser continues, but after that we find again channel 0, in this moment the parser will find that channel 0 is busy and will stop parsing.
All the executions take place in a beat quarter's, so the parser will execute the three note messages and will pause until the next beat quarter begins, it decrements each channel's note duration and when it reaches to 0 beat quarters left the channel is placed in idle mode.When this happensthe parser will continue and process the last three notes (as all the three chanels will be idle).

### Channel groups

You already have seen the "MXX" command which enables a channel to execute commands over it. This is perfect for puntual changes, but... what if you have a group of instruments that will play always along using the same partiture or shifted one octave?
Well, for this case you can use channel groups. Let's see an example.

    M00P040M01P041M02P008
    n0200001+
    n1300-01002+
    N0abcN1def

On the first line we can see a new command, PXXX, this command changes the patch (instrument) on the current active channel or group. In this case it's configuring the channel 0 as violin, channel 1 as viola and channel 2 as glokenspiel.

Next comes the first group define: nXYZZO...ZZO
X is the group number we're defining, 0 to 9, you can create up to 10 groups.
Y is the number of channels this group has, it can go from 1 to 9.
ZZO is the configuration of each channel, being ZZ the channel number and O the octave offset (0, + or -)

    n0200001+

So, this group is using channel 0 (violin) on the current octave and channel 1 (viola) one octave higher.

    n1300-01002+

The next group uses the three channels, violin one octave lower, viola on current octave and glokenspiel one octave higher.

And finally we play some notes

    N0abcN1def

First group zero is activated and notes a, b and c will be played sequentially on the violin and viola, and when they finish the group 1 is activated and notes d, e, f will be played sequentially on the violin, viola and glokenspiel.

To continue the parsing all the channels in a group must be in idle state, per example: 

    M00aN0b

This will play the note A on the channel 0, will activate the group zero and will pause until the channel 0 is idle as it's part of the group zero.

### Mode 0 syntax

The syntax for the streams is this (all XX params must be specified, per example MXX can be M01, M12, etc):

* 1-5: note duration, stablishes the note duration. Persistent. 1 = 1/4b, 2 = 2/4b, 3 = 1b, 4 = 2b, 5 = 4b
* a-g: play a note on the current octave.
* A-G: play a note one octave higher than the current.
* .: Silence
* #: next played note will sharp. Transient.
* $: next note will be flat. Transient.
* MXX: change current channel to channel XX and enter single mode
* NX: change current group to group X and enter group mode
* OX: change current octave (0-9)
* PXXX: change current channel/group patch
* VXXX: change current channel/group volume
* @XXYYY: execute the controller XX with the value YYY over the current channel/group
* TXXX: change the tempo (expressed in BPMs)
* &lt;XXX: change note on velocity
* &gt;XXX: change note off velocity
* nXYZZO...ZZO: create a group, check the groups explanation for more info.
* R: resets the device but keeps it in mode 1.

## The MIDI player

In the example I have included a very basic editor for the mode 1 written in ZX Basic.

Anything that you enter will be stored as a buffer except for specific commands:

* reset: resets the device and places it in mode 1
* delete: deletes the last stored buffer
* edit (n) (buf): replaces the buffer (n) with (buf)
* erase: completely erases the current buffers
* cursor (n): changes the buffer cursor to the buffer (n)
* list: shows all the stored buffers
* sample: loads a sample song (the blue danube) on the buffers
* play: plays the stored buffers

The player allows up to 128 buffers (0 to 127) to be set, so your max song length will be 8Kb long (!!!)