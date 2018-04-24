# Arduino IDE Setup

* [Download and Install the Arduino IDE](https://www.arduino.cc/en/Main/Software) for your platform.
* Obtain a USB 2.0 Male to micro B cable. 

## Add ESP8266 12E Boards

Add support for our microprocessor to the Arduino IDE:

* Open the preferences window from the Arduino IDE. 
    * For Windows, Go to File > Preferences
    * For Mac, Go to Arduino > Preferences
* Enter http://arduino.esp8266.com/stable/package_esp8266com_index.json into the “Additional Board Manager URLs” field.
* Go to Tools > Board > Boards Manager and open the "Board Manager" window.
* Scroll down, select the "esp8266 by ESP8266 Community" option and click install
* Choose the "NodeMCU 1.0 (ESP8266-12E Module)" board from Tools > Board > Generic ESP8266 Module

 
## Add Libraries

### Add Libraries on Mac 

### Add Libraries on Linux

Run these commands in Linux to install supporting libraries. 
Note that a restart of Arduino IDE may be required. 

```
cd ~/Arduino
git clone git@github.com:adafruit/Adafruit-GFX-Library.git
git clone git@github.com:adafruit/Adafruit_SSD1306.git
git clone git@github.com:pololu/apa102-arduino.git
git clone git@github.com:ivanseidel/ArduinoThread.git
```

### Add Libraries on Windows

# Make Changes

## Change Wireless Settings

# Download the Code
