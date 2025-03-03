```
default_layout:
  images:
    1:
      image: empty
    2:
      image: first
      listener:
        class: health_before
    4:
      image: yellow
      listener:
        class: health
      conditions:
        1:
          first: health_percentage
          second: 0.33
          operation: ">="
        2:
          first: health_percentage
          second: 0.66
          operation: "<"
  texts:
    1:
      text: default_text
      pattern: "[entity_name]"
      align: center
      x: 60
      y: 20
      scale: 0.5
```

# Common Options
## scale
applies to images and text.

you can increase and decrease the size.

default : 1

ex. `scale: 0.5`

## layer
priority to display when overlapping.

higher the number, the higher the priority.

default : 0

ex. `layer: 1`

## x,y coordinates
coordinates of the layout can be moved in pixels.

you can move the entire layout or customize it individually.

**Decimal numbers are not possible**.

default : 0

ex.

`x: 10`

`y: -10`

# images layout
```
default_layout:
  images:
    1:
      image: single
    3:
      image: listener
      listener:
        class: health
      conditions:
        1:
          first: health_percentage
          second: 0.33
          operation: "<"
```
load the images you set in the [images](https://github.com/toxicity188/BetterHealthBar3/wiki/images) folder.
## listener
```
default_layout:
  images:
    1:
      image: listener
      listener:
        class: health
```
In images, you decide which element to link the configured images with.

The types are listed in the features/placeholders section of the wiki.

# texts layout
## text
specifies the [font](https://github.com/toxicity188/BetterHealthBar3/wiki/fonts) to use.

font is named `example_font` if you follow the documentation.

ex. `name: example_font`

## align
this refers to how the text should be aligned.

types: left, center, right

ex. `align: center`

![](https://i.imgur.com/SJZ1sBv.png)

## pattern
define the text to display.

[PAPI](https://github.com/toxicity188/BetterHud/wiki/placeholders) can be used, and can be mixed with plain text.

ex. `pattern: "Lv. [mmocore_level]"`

***
and you can add color and text formatting.

color type : `<#hex>, <black>, <gold>, <gray>, <blue>, <green>, <aqua>, <red>, <yellow>, <white>`

format type : `bold <b>, obfuscated <obf>`

![](https://i.imgur.com/rBn9ONM.png)

![](https://i.imgur.com/SEFS5XA.png)

## outline
whether or not to put a drop shadow on the text.

if text is on top of an image, you can't show a drop shadow.

however, if it has a higher layer value than the image, it will show.

ex. `outline: true`

![](https://i.imgur.com/z2YJjyX.png)
