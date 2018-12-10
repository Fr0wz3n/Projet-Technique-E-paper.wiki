# WaveShare E-Paper screen 2.13" 

[![Screen-Epaper-Orientation.png](https://i.postimg.cc/SjFtHNgH/Screen-Epaper-Orientation.png)](https://postimg.cc/n92kDZb1)

These methods are used with the object **display**. 

### Example
```cpp

display.setRotation(1);
```

## display():
Refresh the screen

### Example

```cpp

display.display();
```

## setRotation(arg1): 
Move from corner to corner of the origin point and do this clockwise clockwise. 

**arg1**
* 0 (default value) : 0°
* 1 : +90°
* 2 : 180°
* 3 : -90°

### Example

```cpp

display.setRotation(2);
```

## setFont(&arg1)
Apply the font

**arg1**: font come from Adafruit-GFC-Library/Fonts/… .h

* [AdafruitFont](https://github.com/adafruit/Adafruit-GFX-Library/tree/master/Fonts)

### Example

```cpp

display.setFont(&FreeMono12pt7b);
```

## setTextColor(arg1)
change the color of the text

**arg1**: GXEPD_BLACK, GxEPD_DARKGREY, GxEPD_LIGHTGREY, GxEPD_WHITE

### Example

``` cpp

display.setTextColor(GxEPD_WHITE);
```


## width()
return the width of the screen

### Example

``` cpp

display.width();
```

## height()
return the height of the screen

### Example

``` cpp

display.height();
```

## println(arg1)
display the _arg1_ : 
* uint8_t
* uint16_t
* float
* anything between "" (that is supported by the font)

### Example

``` cpp

display.println("Hello World");
display.println(12);
```

## setFullWindow()
use the whole window of the screen

### Example

``` cpp

display.setFullWindow();
```


## firstPage()


### Example

``` cpp

```

## nextPage()
update the screen

### Example

``` cpp
display.nextPage();
```

## fillScreen(arg1)
fill the background with a color 
* arg1 : GxEPD_WHITE ; GxEPD_BLACK
### Example

``` cpp

display.fillScreen(GxEPD_WHITE);
```

## setCursor(x,y)
set the cursor at the coordinate x and y. Their position depends of the origin.

### Example

```cpp

display.setCursor(50,87);
```

## drawLine(posX0,posY0,posX1,posY1,textColor)
draw a line at the coordinate (posX0,posY0) to (posX1,posY1) using the textColor

* textColor : GxEPD_BLACK ; GxEPD_WHITE

```cpp

display.drawLine(10,10,30,70,GxEPD_BLACK);
```

