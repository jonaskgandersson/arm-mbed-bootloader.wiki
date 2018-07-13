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
+————————————-—--+
| 1 check hw     |
|   init env.    |
+————————————--——+
         |
         V
+—————————————-—-+
| 2  read boot   |
|    status      |
+———————————-————+
         |
         V
+——————————————--+
| 3  read active |
|    fw heade    |
+——————————————-—+
         |
         V
+——————————————--+         +——————————————--+
| 4  check for   |         | 4b verify sign |
|    new fw      |  NEW -> |    read header | 
|                |         |                |
+——————————————-—+         +————————————————+
         | NO                       ^
         v                          |
+——————————————--+         +——————————————--+
| 5 check loaded |         | 5b check for   |
|   fw           |  BAD -> |    last good or| 
|                |         |    default fw  |
+——————————————-—+         +———————————————-+


```