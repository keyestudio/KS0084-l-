### Project 12: Analog Sound Sensor

![](media/image-20251125092150142.png)

**1.Introduction**
Analog Sound Sensor is typically used in detecting the loudness in ambient environment. The Arduino can collect its output signal by imitating the input interface. You can use it to make some interesting interactive works such as a voice operated switch.

**2.Specification**

- Supply Voltage: 3.3V to 5V
- Detecting sound intensity
- Interface: Analog
- Size: 30*20mm
- Weight: 4g

**3.Connection Diagram**

![](media/image-20251125174219359.png)

**4.Sample Code**

```c
void setup()
{
  Serial.begin(9600); // open serial port, set the baud rate to 9600 bps
}

void loop()
{
      int val;
      val=analogRead(0);   //connect mic sensor to Analog 0
      Serial.println(val,DEC);//print the sound value to serial        
      delay(100);
}
```



