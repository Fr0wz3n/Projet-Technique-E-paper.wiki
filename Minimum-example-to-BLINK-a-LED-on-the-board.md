# Windows 10

### Install the IDE Arduino

* https://www.arduino.cc/en/Main/Software

### Install the library ESP32 (ESP32 by Espressif Systems)

* https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md

### Install the drivers to select port (UART)

* https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers

### Select card "TTGO LoRa-OLED V1" on the Arduino IDE 

[![LED-IO22.png](https://i.postimg.cc/NG3DgHvN/LED-IO22.png)](https://postimg.cc/4n1VPndt)

### Try this code using pin 22



```Arduino
#define LED_BUILTIN 22
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```
