# The ZXShield class

The ZXShield class is the static class that controls the system. You will use it to configure your peripheral and ROM and enable the system. Also, it controls the additional functions.

## List of general functions

* static inline void Initialize();
* static inline byte InputByte();
* static inline void OutputPeripheralByte(byte Value);
* static inline void OutputROMByte(byte Value);
* static inline void ReleaseTrap();
* static inline void ResetCPU();
* static inline void NMI();
* static inline void INT();

### Initialize()

This function should be the first call in your program, it initializes the system, configures the IO ports an frees the Spectrum CPU.

### InputByte()

This function reads the actual value present on the data bus. If you call it outside the IO/memory interrupts it's value isn't granted to be real.

### OutputPeripheralByte(byte Value)

This function writes the specified value to the data bus. It has the timming to be used for peripheral response. It should not be called outside the IO/memory interrupts as another device may be using the bus and it will have unexpected results.

### OutputROMByte(byte Value)

This function writes the specified value to the data bus. It has the timming to be used for ROM response. It should not be called outside the IO/memory interrupts as another device may be using the bus and it will have unexpected results.

### ReleaseTrap()

Calling this function will release the CPU from the WAIT state. The InputByte and OutputXXXByte functions already call it to speed up execution. You only need to call it if don't want to read or write from/to the data bus in an IO/memory interrupt.

### ResetCPU()

As it name indicates calling this function will reset the Z80 CPU.

### NMI()

Calling this function will raise a non-maskable interrupt on the Z80 CPU. Usually a NMI would be used to enable the ROM but it's not necessary to call it sepparatedly as one of the ROM functions already does that, you should call it only in case that it's for a different purpose than enabling a ROM.

### INT()

Calling this function will raise an interrupt on the Z80 CPU.




## List of peripheral functions

* static inline void EnablePeripheral();
* static inline void DisablePeripheral();

### EnablePeripheral()

Calling this function will enable the CPU trap and the interrupt handler for the peripheral requests to the ports 241, 243, 245 and 247.

### DisablePeripheral()

Calling this function disables the CPU trap and the interrupt handler for the peripheral requests.

## List of ROM functions

* static inline void EnableROM();
* static inline void EnableROMWithNMI();
* static inline void DisableROM();

### EnableROM()

Calling this function will enable the CPU trap and the interrupt handler for the memory requests to the addresses between 0 and 16383.

### EnableROMWithNMI()

Like EnableRom() this function enables the CPU trap and interrupt handler for the memory requests, but also rises an NMI simultaneously guaranteeing that no call to the older rom could be done.

### DisableROM()

Calling this function disables the CPU trap and the interrupt handler for the memory requests.

## Initialization example

```
// the setup function runs once when you press reset or power the board
void setup() 
{
    //Initialize the shield
    ZXShield::Initialize();

    {...} //Confgure it as needed

    //Reset the CPU
    ZXShield::ResetCPU();
}
```