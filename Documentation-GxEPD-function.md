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

##


