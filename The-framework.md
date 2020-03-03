# The framework

Along the hardware I have developed a framework to make the implementation of peripheral or ROM's as easy as possible. When I created it I was seeking ease of use and speed. To achieve the maximum possible speed the framework avoids the usage of the Arduino functions to read/write from digital IO's and instead and instead use direct port manipulation.
If you plan to implement anything without the framework I would recommend to do the same, the Arduino's functions are very slow and will hurt the performance.

The framework is divided in three major parts: the ZXShield class, the ZXPeripheral class and the ZXROM class.

The ZXShield is the static class that controls the shield's operation. Also it includes an instance of the ZXPeripheral and ZXROM classes ready to use.

The ZXPeripheral is the class that it's used to implement a peripheral and holds the register system

# ON WORK

