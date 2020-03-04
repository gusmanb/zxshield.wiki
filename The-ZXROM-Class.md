# The ZXROM Class

This class is the responsible of handling memory requests. The class can work in two modes, pure ROM mode and custom mode.
In pure ROM mode a PROGMEM array is set as the ROM and the class will work by itself without the need of any other code, while in custom mode a callback is set and it will be responsability of the programmer to properly handle the memory requests.

## ROM mode

This is the most simple but still useful mode. Let's put an example, if you are developing a ROM for the spectrum or want to test an alternative one, instead of using an emulator or an EPROM you can use the ZXShield and test it on the real machine.

The setup is very easy:

```
// the setup function runs once when you press reset or power the board
void setup() 
{
    //Initialize the shield
    ZXShield::Initialize();

    //Assing the ROM code
    ZXShield::ROM.SetROM(ROMCode);
    //Enable it
    ZXShield::EnableROM();

    //Reset the CPU
    ZXShield::ResetCPU();
}
```

In this moment the spectrum will reboot and the new ROM will start working.

## Custom mode

In this mode the programmer will be in charge of handling the memory requests, read and write, this gives total flexibility to do anything.

This is how the setup would look:

```
// the setup function runs once when you press reset or power the board
void setup() 
{
    //Initialize the shield
    ZXShield::Initialize();

    //Assing the ROM code
    ZXShield::ROM.SetROMHandler(Handler);

    //Reset the CPU
    ZXShield::ResetCPU();
}
```

In this example the ROM isn't replaced immediately to also show a second way to enable the ROM, using a NMI.
Let's suppose this scenerio: you want to execute a program arbitrarily while another program is running in the spectrum, and this program must store variables that Arduino later will read.

To achieve that first you need some storage available: a memory array, an external flash, sram or whatever you want. For the shake of simplicity in this example we will use a byte array.

```
volatile byte virtualMemory[4096];
```

Note that it's declared as volatile, this is very important if you will read/write data to it outside interrupts (use the data in your main program). If you don't delcare it as volatile the compiler may optimze the code and use cached values, and that's something that we don't want.

Now, we need to load our program in this memory array, so per example we can copy it from a PROGMEM array:

```
//Clear the array
memset((byte*)virtualRAM, 0, 4096);
//Copy our program
memcpy_P((byte*)virtualMemory, OurProgram, OurProgramLength);
```

Ok, so, now we have our program copied into the virtual RAM ready to work. It's time to write the handler. First we will start with the most basic possible handler:

```
void Handler(word Address, byte Operation)
{
    //Is the request in the virtual ram's space?
    if (Address < 4096)
    {
        //Is this a read or write request?
        if (Operation)
            virtualMemory[Address] = ZXShield::InputByte(); //Store data
        else
            ZXShield::OutputROMByte(virtualRAM[Address]); //send data
    }
    else
    {
        
        //Is this a write request?
        if (Operation)
            ZXShield::ReleaseTrap(); //Ignore the data, we must release the CPU trap
        else
            ZXShield::OutputROMByte(0); //return 0, if this is an instruction it will execute a NOP
    }
}
```

Now we have a functional handler ready to process memory requests. We only need to enable the ROM and it will start executing. Per example, lets suppose we want to enable it when the user presses a button, we can do something like this:

```
void loop()
{
    //Assumes pin7 is configured as digital input with pullup
    if(!digitalRead(7))
    {

        //Wait until the user releases the button and debounce it
        while(!digitalRead(7))
            delay(10);

        //Enable our ROM and raise a NMI
        ZXShield::EnableROMWithNMI();

    }
}
```

With these we have a working ROM that will be enabled when the user presses the button and immediately the CPU will jump to the address 0x0038 starting to execute it.

But here we have a problem, what if we want to return to the old ROM once we have finished our program? This is an easy task. Let's assume our assembler program ends at the address 0x0800, we can do this:

```

    //We're inside the ROM handler

    if (Address < 4096)
    {
        //Is this a read or write request?
        if (Operation)
            virtualMemory[Address] = ZXShield::InputByte(); //Store data
        else
        {
            //Disable our ROM if this is the exit address
            if(Address == 0x800)
                ZXShield::DisableROM();

            ZXShield::OutputROMByte(virtualRAM[Address]); //send data
        }
    }

```

Easy, right? Now our program will be executed when the user presses the button and the original ROM will be restored when our program has finished.