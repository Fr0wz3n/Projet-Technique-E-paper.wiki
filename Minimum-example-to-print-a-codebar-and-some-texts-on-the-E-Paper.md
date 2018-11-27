# Windows 10

### Install the IDE Arduino

* https://www.arduino.cc/en/Main/Software

### Install the "ESP32 (ESP32 by Espressif Systems)"

* Sketch/Include Library/Manage Librairies
* https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md

### Install the library of "GxEPD2 (Jean-Marc Zingg)"

* Sketch/Include Library/Manage Librairies
* https://github.com/ZinggJM/GxEPD2

### Install the library of "Adafruit_GFX"

* Sketch/Include Library/Manage Librairies
* https://github.com/adafruit/Adafruit-GFX-Library

### Install the CP210x USB to UART Bridge VCP Drivers

* https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers

### Select card "ESP32 Dev Module" on the Arduino IDE

* Tools/Boards

### Run the following program

### The following picture shows what you should get.

[![IMG-20181127-172509.jpg](https://i.postimg.cc/59LGFTny/IMG-20181127-172509.jpg)](https://postimg.cc/QVNS24LZ)

``` Cpp
// Display Library example for SPI e-paper panels from Dalian Good Display and boards from Waveshare.
// Requires HW SPI and Adafruit_GFX. Caution: these e-papers require 3.3V supply AND data lines!
//
// Display Library based on Demo Example from Good Display: http://www.good-display.com/download_list/downloadcategoryid=34&isMode=false.html
//
// Using example from the Author : Jean-Marc Zingg
//
// Version: see library.properties
//
// Library: https://github.com/ZinggJM/GxEPD2

// Supporting Arduino Forum Topics:
// Waveshare e-paper displays with SPI: http://forum.arduino.cc/index.php?topic=487007.0
// Good Dispay ePaper for Arduino : https://forum.arduino.cc/index.php?topic=436411.0

// mapping suggestion from Waveshare SPI e-Paper to Wemos D1 mini
// BUSY -> D2, RST -> D4, DC -> D3, CS -> D8, CLK -> D5, DIN -> D7, GND -> GND, 3.3V -> 3.3V

// mapping suggestion from Waveshare SPI e-Paper to generic ESP8266
// BUSY -> GPIO4, RST -> GPIO2, DC -> GPIO0, CS -> GPIO15, CLK -> GPIO14, DIN -> GPIO13, GND -> GND, 3.3V -> 3.3V

// mapping of Waveshare e-Paper ESP8266 Driver Board
// BUSY -> GPIO16, RST -> GPIO5, DC -> GPIO4, CS -> GPIO15, CLK -> GPIO14, DIN -> GPIO13, GND -> GND, 3.3V -> 3.3V

// mapping suggestion for ESP32, e.g. LOLIN32, see .../variants/.../pins_arduino.h for your board
// NOTE: there are variants with different pins for SPI ! CHECK SPI PINS OF YOUR BOARD
// BUSY -> 4, RST -> 16, DC -> 17, CS -> SS(5), CLK -> SCK(18), DIN -> MOSI(23), GND -> GND, 3.3V -> 3.3V

// new mapping suggestion for STM32F1, e.g. STM32F103C8T6 "BluePill"
// BUSY -> A1, RST -> A2, DC -> A3, CS-> A4, CLK -> A5, DIN -> A7

// mapping suggestion for AVR, UNO, NANO etc.
// BUSY -> 7, RST -> 9, DC -> 8, CS-> 10, CLK -> 13, DIN -> 11

// base class GxEPD2_GFX can be used to pass references or pointers to the display instance as parameter, uses ~1.2k more code
// enable or disable GxEPD2_GFX base class

// Barcode decoder from https://skyduino.wordpress.com/2012/08/20/arduino-generateur-de-code-barre-type-39/
//Thanks to his code, comments translated by me Alexis DEPLANCHE & Romain JOUYNES

#define ENABLE_GxEPD2_GFX 0

#include <GxEPD2_BW.h>
#include <GxEPD2_3C.h>
#include <Fonts/FreeMonoBold9pt7b.h>
#include <Fonts/FreeMonoBold12pt7b.h>
#include <Fonts/FreeMonoBold18pt7b.h>
#include <Fonts/FreeMono12pt7b.h>
#include <Fonts/FreeMono9pt7b.h>
#include <Adafruit_GFX.h>

GxEPD2_BW<GxEPD2_213, GxEPD2_213::HEIGHT> display(GxEPD2_213(/*CS=5*/ SS, /*DC=*/ 17, /*RST=*/ 16, /*BUSY=*/ 4));

//codebar
#include <pgmspace.h> // Pour PROGMEM
 
/* Defines */
#define STR_BUFFER_SIZE 32 // Taille du buffer pour les caractères (taille max du texte + 2 étoiles + \0)
#define BARCODE_HEIGHT 20 // Hauteur du code barre en pixels
#define X_OFFSET 5         // Décalage en X
#define Y_OFFSET 70        // Décalage en Y

/** 
 * Ascii characters usable in type-39 codebar
 *
 * @var ascii_table
 */
const uint16_t PROGMEM ascii_table[44] = { // Ratio 1/3 -> "0"=x "1"=xxx
  0b111010100010111, // A
  0b101110100010111, // B
  0b111011101000101, // C
  0b101011100010111, // D
  0b111010111000101, // E
  0b101110111000101, // F
  0b101010001110111, // G
  0b111010100011101, // H
  0b101110100011101, // I
  0b101011100011101, // J
  0b111010101000111, // K
  0b101110101000111, // L
  0b111011101010001, // M
  0b101011101000111, // N
  0b111010111010001, // O
  0b101110111010001, // P
  0b101010111000111, // Q
  0b111010101110001, // R
  0b101110101110001, // S
  0b101011101110001, // T
  0b111000101010111, // U
  0b100011101010111, // V
  0b111000111010101, // W
  0b100010111010111, // X
  0b111000101110101, // Y
  0b100011101110101, // Z
  0b101000111011101, // 0
  0b111010001010111, // 1
  0b101110001010111, // 2
  0b111011100010101, // 3
  0b101000111010111, // 4
  0b111010001110101, // 5
  0b101110001110101, // 6
  0b101000101110111, // 7
  0b111010001011101, // 8
  0b101110001011101, // 9
  0b100010101110111, // (moins)
  0b111000101011101, // (point)
  0b100011101011101, // (espace)
  0b100010001000101, // (dollar)
  0b100010001010001, // (slash)
  0b100010100010001, // (plus)
  0b101000100010001, // (modulo)
  0b100010111011101  // (étoile)
};

/**
 * Bufer for the formated text / normalised in type-39 standard
 * @var str_buffer
 */
char str_buffer[STR_BUFFER_SIZE];


/**
 * Drawing function of a type-39 character
 * 
 * @param index : Position of the character inside the buffer
 * @param chrbin, binary representation type-39 of the characte (stored inside the ASCII table)
 */
void draw_char(uint16_t index, uint16_t chrbin) {
  index = (index * 16) + X_OFFSET; // Conversion index -> pixel position + offset
 
  // For every (16 bits) of type-39 characters
  for(uint16_t bitmask = 0b1000000000000000; bitmask != 0; bitmask >>= 1, ++index) {
    if(chrbin & bitmask) {                                                                // If the bit is at the "1" logic state
          display.setCursor(index, index);
          display.drawLine(index, 128, index, 100, GxEPD_BLACK);
          
    } 
  }
}
void draw_barcode(const char *str) {
 
  // Normalisation in standard type-39 of the string
  byte i_str = 0, i_buf = 1;
  while(str[i_str] != 0 && i_buf < (STR_BUFFER_SIZE - 3)) { // For every character of the buffer in thelimit of the buffer size
    switch(str[i_str]) {
    case 'a'...'z': 
      str_buffer[i_buf] = str[i_str] - 32; // Store in uppercase
      break;
 
    case 'A'...'Z':
    case '0'...'9': 
    case '-':
    case '.':   
    case ' ':
    case '$':   
    case '/':   
    case '+':
    case '%':
    //case '*':
      str_buffer[i_buf] = str[i_str]; // Storage as is
      break;
 
    default:
      ++i_str; // Others characters are ignored
      continue;
    }
 
    ++i_str;
    ++i_buf;
  }
 
  // Draw the barcode only if the final string is not empty
  if(i_buf == 0) return;
 
  // add delimiting of the string (* + text + * + \0)
  str_buffer[0] = '*';  
  str_buffer[i_buf] = '*';  
  str_buffer[++i_buf] = '\0';
 
  // Dessine chaque caractère
  i_buf = 0;
  uint16_t chrbin;
  while(str_buffer[i_buf] != 0) { // To the end of the string
    switch(str_buffer[i_buf]) {    // According to the character
    case 'A'...'Z':
      chrbin = pgm_read_word(ascii_table + (str_buffer[i_buf] - 'A'));
      break;
 
    case '0'...'9':
      chrbin = pgm_read_word(ascii_table + (str_buffer[i_buf] - '0') + 26);
      break;
 
    case '-':
      chrbin = pgm_read_word(ascii_table + 36);
      break;
 
    case '.':
      chrbin = pgm_read_word(ascii_table + 37);
      break;
 
    case ' ':
      chrbin = pgm_read_word(ascii_table + 38);
      break;
 
    case '$':
      chrbin = pgm_read_word(ascii_table + 39);
      break;
 
    case '/':
      chrbin = pgm_read_word(ascii_table + 40);
      break;
 
    case '+':
      chrbin = pgm_read_word(ascii_table + 41);
      break;
 
    case '%':
      chrbin = pgm_read_word(ascii_table + 42);
      break;
 
    case '*':
      chrbin = pgm_read_word(ascii_table + 43);
      break;
    }
    draw_char(i_buf, chrbin); // display the character
    ++i_buf;
  }
}


void setup()
{
  Serial.begin(115200);
  Serial.println();
  Serial.println("setup");
  display.init(115200);
  Serial.println("setup done");

  display.setRotation(1);
  display.setFont(&FreeMonoBold9pt7b);
  display.setTextColor(GxEPD_BLACK);
  display.setFullWindow();
  display.fillScreen(GxEPD_WHITE);

  //codebar
  draw_barcode("PatateNoirm42"); // 13 characteres max

  //title
  display.setCursor(10,34);
  display.setFont(&FreeMonoBold12pt7b);
  display.println("Patate");

  //price
  display.setCursor(120,34);
  display.setFont(&FreeMono9pt7b);
  display.println("0,42Euro/kg");
  
  //description
  display.setCursor(10,65);
  display.setFont(&FreeMono9pt7b);
  display.println("Patate de l'Ile de Noirmoutiers");
  
  display.nextPage();
  
  
}

void loop()
{
}

```