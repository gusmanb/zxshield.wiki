# The ZXPeripheral class

This class is the responsible of handling IO requests. Usually peripherals act as integrated IC's when they have complex functions, and the ZXPeripheral mimics this behavior.
Usually an IC with complex functions has a set of registers and by manipulating them you access to it's functionalities. That's what the ZXPeripheral class does.

## The register system

The register system can handle up to 32 registers and these can be of three different types: byte, integer and stream.

* A byte register is the most basic one and can hold a single byte. 
* An integer register holds four bytes that represent a 32 bit signed integer in little endian mode. 
* A stream register is a register with variable size that can hold up to 64 bytes.

Each register can be manipulated from the ZXShield and the speccy, to manipulate it from the ZXShield the framework implements many static functions for simplicity but you can also access to the underlying structures to do direct manipulation. From the spectrum side you can manipulate them through four IO ports:

* Port 241, control port.
   * Writing to this port enables a register
   * Reading from this port returns the enabled register's properties
   * If no register is enabled reading from it will return 0xFF

* Port 243, size port
   * Writing to this port stablishes the size of the enabled register (only on stream registers)
   * Reading from this port will return the enabled register size
   * If no register is enabled reading from it will return 0xFF

* Port 245, data port
   * Writing to this port will change the value of the enabled register
   * Reading from this port will return the value of the enabled register
   * If no register is enabled reading from it will return 0xFF

* Port 247, application port
   * Reading or writing to this register will raise the corresponding callbacks if set
   * If no read callback is associated reading from it will return an undefined value
   * Using the application port does not require the usage of any register

### Register properties

When the spectrum reads from the port 241 the ZXShield will return a byte with the enabled register's properties. This byte has this flag mapping:

* Bit 0-1, register type (0 = byte, 1 = integer, 2 = stream)
* Bit 2, read permission, if true the spectrum can read from this register
* Bit 3, write permission, if true the spectrum can write and change the register's size

### Creating a register

To create a register you must call the `CreateRegister` function from the instanced ZXPeripheral class.
```
    ZXShield::Peripheral.CreateRegister(...);
```

The most basic register is one that has no callbacks, it only holds data that can be read/writen from the spectrum and/or the ZXShield.

To create a register of this type you must at least provide:

* RegNumber, this is the number that you will use to access it
* Type, it can be `BYTE_R`, `INT_R` or `STREAM_R`
* AllowRead, if true the spectrum side can read this register
* AllowWrite, if true the spectrum side can write this register

When a register holds more than one byte internally holds a displacement pointer. This pointer is reset when the spectrum enables the register or writes the register's size, and increments automatically when a read/write operation is executed on it. Trying to read beyond the register's size will return 0xFF.

### Register callbacks

As you can see this is a simple form of storage, nothing else, to achieve the real functionality of a complex IC we will need to attach the register's callbacks specifying them when calling `CreateRegister`. 

There are two types of callbacks from the perspective of the spectrum, synchronous and asynchronous. Synchronous callbacks will retain the spectrum CPU until it has been processed, on the other side asynchronous callbacks will not retain the CPU.

The available callbacks are these:

* ActivateRegister, asynchronous, raised when the spectrum enables a register.
* BeginRegisterRead, synchronous, raised when the spectrum tries to read the first byte of a register.
* EndRegisterRead, asynchronous, raised when the spectrum reads the last byte of a register.
* BeginRegisterWrite, asynchronous, raised when the spectrum tries to write the first byte of a register.
* EndRegisterWrite, asynchronous, raised when the spectrum writes the last byte of a register.
* BeginSizeRead, synchronous, raised when the spectrum tries to read a register's size. Only available for stream registers.
* EndSizeRead, asynchronous, raised when the spectrum finishes reading a register's size. Only available for stream registers.
* BeginSizeWrite, asynchronous, raised when the spectrum begins to change a register's size. Only available for stream registers.
* EndSizeWrite, asynchronous, raised when the spectrum finishes changing a register's size. Only available for stream registers.

All the callbacks are optional parameters so you only need to specify the ones you want. Per example, if you want to attach the BeginRegisterWrite you would write something like this:

```
    ZXShield::Peripheral.CreateRegister(0, BYTE_R, true, true, NULL, NULL, RegisterRead);
```

As many of the callbacks are asynchronous overlapping opperations may happen, to avoid this you have two options:

1. Disable interrupts inside the callback
   * This will retain the CPU if the spectrum does another request to the ZXShield until the interrupts are re-enabled.
2. Lock the register
   * The ZXPeripheral incorporates a lock system, you can lock a register up to 255 times, this has the advantage that will not retain the CPU.
   * While a register is locked reading it's size or properties will return 0xFA.

### Manipulating registers

In order to manipulate registers the ZXShield incorporates various functions to achieve it. Also, you can manipulate the registers inside a callback or on your program's flow.

If you want to manipulate the register inside a callback the callback will provide you a pointer to the related register, if you want to manipulate it outside a callback of form a callback of a differente register you must retrieve it from the peripheral through it's number:
```
   PREGISTER reg = ZXShield::Peripheral.GetRegister(RegNumber);
```

Once you have a reference you can use the available functions to manipulate it:

* SetXXXValue: changes the register's value. XXX is the register type (Byte, Int, Stream).
* GetXXXValue: retrieves the register's value. XXX is the register type (Byte, Int, Stream).
* GetStreamLength: retrieves a stream register's size.
* LockRegister: Increments the register's lock count.
* UnlockRegister: Decrements the register's lock count.

There is no intrinsic function to set a stream register's length because writing it's value will change it's size.

## Application callbacks

The ZXPeripheral class also have two callback fields available to the application: `ReadRequest` and `WriteRequest`
If you want to handle the port 247 then you should attach these callbacks and handle manually these requests.

The ReadRequest is synchronous while the WriteRequest is asynchronous.

## ZXPeripheral types

### Callbacks

* `typedef void (*REGISTER_CALLBACK)(PREGISTER Register)`
   * This is the type of callback used by the regular register callbacks.
* `typedef byte (*IOREAD_CALLBACK)()`
   * This is the type of callback used to handle read operations in the application port.
* `typedef void (*IOWRITE_CALLBACK)(byte Value)`
   * This is the type of callback used to handle write operations in the application port.

### Structures

* `typedef struct _REGISTER {...} REGISTER, *PREGISTER;`
   * This structure is the base for any register.
* `typedef struct _BYTE_REGISTER {...} BYTE_REGISTER, *PBYTE_REGISTER;`
   * This structure holds the value and callbacks of a byte register.
* `typedef struct _INT_REGISTER {...} INT_REGISTER, *PINT_REGISTER;`
   * This structure holds the value and callbacks of an integer register.
* `typedef struct _INT_REGISTER {...} INT_REGISTER, *PINT_REGISTER;`
   * This structure holds the value and callbacks of an integer register.
* `typedef struct _STREAM_REGISTER {...} STREAM_REGISTER, *PSTREAM_REGISTER;`
   * This structure holds the value, size and callbacks of a stream register.

## The ZXPeripheral class

### Fields

* ReadRequest, IOREAD_CALLBACK, holds the read callback for the application port requests
* WriteRequest, IOWRITE_CALLBACK, holds the write callback for the application port requests

### Instance functions

* CreateRegister. Creates a new register in the peripheral.
   * Parameter RegNumber, byte, specifies the register number
   * Parameter Type, byte, specifies the register type (BYTE_R, INT_R or STREAM_R)
   * Parameter AllowRead, boolean, specifies if the register can be read by the spectrum
   * Parameter AllowWrite, boolean, specifies if the register can be writen by the spectrum
   * Parameter ActivateRegister, REGISTER_CALLBACK, optional, assigns the ActivateRegister callback
   * Parameter BeginRegisterRead, REGISTER_CALLBACK, optional, assigns the BeginRegisterRead callback
   * Parameter BeginRegisterWrite, REGISTER_CALLBACK, optional, assigns the BeginRegisterWrite callback
   * Parameter EndRegisterRead, REGISTER_CALLBACK, optional, assigns the EndRegisterRead callback
   * Parameter EndRegisterWrite, REGISTER_CALLBACK, optional, assigns the EndRegisterWrite callback
   * Parameter BeginSizeRead, REGISTER_CALLBACK, optional, assigns the BeginSizeRead callback
   * Parameter BeginSizeWrite, REGISTER_CALLBACK, optional, assigns the BeginSizeWrite callback
   * Parameter EndSizeRead, REGISTER_CALLBACK, optional, assigns the EndSizeRead callback
   * Parameter EndSizeWrite, REGISTER_CALLBACK, optional, assigns the EndSizeWrite callback
   * Return value, type PREGISTER, returns a pointer to the new register
* GetRegister. Retrieves an existing register from the peripheral
   * Parameter RegNumber, byte, specifies the register number
   * Return value, type PREGISTER, returns a pointer to the specified register if exists, else NULL
* DeleteRegister. Deletes a register from the peripheral
   * Parameter RegNumber, byte, specifies the register number
* DataReady. Internal usage for the ZXShield

### Static functions

* SetByteValue. Changes a byte register's value
   * Parameter Register, type PREGISTER, pointer to the register to modify
   * Parameter Value, type byte, value to assign to the register
* SetIntValue. Changes an integer register's value
   * Parameter Register, type PREGISTER, pointer to the register to modify
   * Parameter Value, type long, value to assign to the register
* SetStreamValue. Changes a stream register's value and size
   * Parameter Register, type PREGISTER, pointer to the register to modify
   * Parameter Value, type const char *, pointer to a const char buffer with the value to assign
   * Parameter Length, type byte, specifies the number of bytes to copy from the buffer
* SetStreamValue. Changes a stream register's value and size
   * Parameter Register, type PREGISTER, pointer to the register to modify
   * Parameter Value, type const char *, pointer to a null terminated const char buffer with the value to assign
* GetByteValue. Retrieves a byte register's value
   * Parameter Register, type PREGISTER, pointer to the register to read
   * Return value, type byte, the register's value
* GetIntValue. Retrieves an integer register's value
   * Parameter Register, type PREGISTER, pointer to the register to read
   * Return value, type long, the register's value
* GetStreamValue. Retrieves a stream register's value
   * Parameter Register, type PREGISTER, pointer to the register to read
   * Parameter Target, buffer where to copy the register's value. It must have enough space (max. 64 bytes)
   * Return value, type int, the number of bytes copied
* GetStreamLength. Retrieves a stream register's size
   * Parameter Register, type PREGISTER, pointer to the register to get it's size
   * Return value, type int, the register's size
* LockRegister. Increments the lock count for the specified register
   * Parameter Register, type PREGISTER, pointer to the register lock
* UnlockRegister. Decrements the lock count for the specified register
   * Parameter Register, type PREGISTER, pointer to the register to unlock