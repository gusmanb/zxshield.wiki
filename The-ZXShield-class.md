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

## List of peripheral functions

* static inline void EnablePeripheral();
* static inline void DisablePeripheral();

## List of ROM functions

static inline void EnableROM();
static inline void EnableROMWithNMI();
static inline void DisableROM();

