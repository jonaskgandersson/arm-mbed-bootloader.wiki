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
| Application header  |
+—————————————————————+   App. first address
|  fw - certificates  |
| - - - - - - - — - - |
|   mbed-bootloader   |
|                     |
+---------------------+   First address of flash
```
