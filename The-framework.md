# The framework

Along the hardware I have developed a framework to make the implementation of peripherals or ROMs as easy as possible. When I created it I was seeking ease of use and speed. To achieve the maximum possible speed the framework avoids the usage of the Arduino functions to read/write from digital IO's and instead and instead use direct port manipulation.
If you plan to implement anything without the framework I would recommend to do the same, the Arduino's functions are very slow and will hurt the performance.

The framework is divided in three major parts: the ZXShield class, the ZXPeripheral class and the ZXROM class.

The ZXShield is a static class with one instance of the ZXPeripheral and ZXROM classes and acts as the main entrance point of the system, the ZXPeripheral is the class that acts as as peripheral and holds the register system and the ZXROM class is the one that allows to implement virtual ROM's.