Welcome to the bleJsonRW wiki!

# Scan device
utility/scan.py to to scan the bluetooth device

# BleConnection 


BleConnection object take as the first argument the mac address of the device with which we want to connect, and as second argument a function that is run when is receive a notification

```python
from  ble.bleConnection import BleConnection

def printData(mes):
    print(mes)

esp32Connection = BleConnection("30:ae:a4:97:9f:32", printData)
```

In this example, when arrive a notification from device "30:ae:a4:97:9f:32", the notification will be printed 

BleConnection run a thread to maintain connection with the device

