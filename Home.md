Welcome to the arm-mbed-bootloader wiki!


#### Program structure in mbed flash memory:
```
+---------------------+   First address of RAM
|                     |   Last address of flash
|                     |
|   mbed-application  |
|                     |
|                     |
|                     |
|                     |
|                     |
|                     |
| - - - - - - - - - - |
| application header  |
+—————————————————————+   App. first address
|  fw - certificates  |
| - - - - - - - — - - |
|   mbed-bootloader   |
|                     |
+---------------------+   First address of flash
```
#### Boot flow
```
+-----------+       +-----------+
|1 INIT     |  err  |1b  HW err |
|  Check HW +------->    Flash e|
|  Init HW  |       |    SD err |
+-----------+       +-----------+
      |ok 
      |   
+-----v-----+       +-----------+       +-----------+
|2  Read    |malfunc|2b Watchdog|       |2c Load    |   
|   device  +------->   Brownout+------->   stable? |
|   status  |       |   Bad FW  |       |   default?|
+-----------+       +-----+-----+       +-----+-----+
      |ok                 v                   |   
      +<------------------+-------------------+
      |
+-----v-----+
|3  Read    |   
|   active  |
|   FW head.|
+-----------+
      |ok 
      |   
+-----v-----+       +-----------+       +-----------+
|4  Check   | new   |4b Checksum|       |4c Write   |   
|   for new +------->   Sign.   +------->   new FW  |
|   FW      |       |   Decrypt?|       |           |   
+-----------+       +-----+-----+       +-----------+
      |no                 v                   |ok 
      +<------------------+-------------------+
      |   
+-----v-----+       +-----------+       +-----------+
|5  Check   |  err  |5b Set     |       |2c Load    |   
|   active  +------->   device  +------->   stable? |
|   FW      |       |   status  |       |   default?|
+-----------+       +-----------+       +-----+-----+
      |ok                                     |   
      +<--------------------------------------+
      |
+-----v-----+
|6  Boot    |   
|   applica.|
|           |   
+-----------+
      |reset   
      |   
+-----v-----+
|7 Reset    |   
|           |   
|           |   
+-----------+

```