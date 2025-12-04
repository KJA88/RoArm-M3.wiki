UART / Serial Communication Guide

The arm communicates through a virtual COM port over USB-C.

Connection Parameters

Baud: 115200

8-N-1

No flow control

Python Example
import serial
ser = serial.Serial("COM3", 115200)
ser.write(b'{"T":210,"cmd":0}\n')
print(ser.readline().decode())

Troubleshooting

If no output appears, send:

{"T":105}


If servos resist movement: torque is ON (use cmd:0).