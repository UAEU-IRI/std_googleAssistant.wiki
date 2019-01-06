```python
# example: send 'a' every second

import serial
from time import sleep

obj=serial.Serial('/dev/ttyS0',9600)

while True:
   obj.write('a')
   sleep(1)


```