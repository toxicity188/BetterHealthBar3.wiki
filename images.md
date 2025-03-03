depends on whether the image is a single or listener.

single is used to simply place an image and is universal.

listener is used to create a variable bar, such as health.

# type: single

```
image_id:
  type: single
  file: "example.png"
```
you can load the example.png file with the id named 'image_id' in the assets folder.
![](https://i.imgur.com/WZUoAZR.png)

# type: listener
```
first:
  type: listener
  file: first.png
  split-type: left
  split: 25
```
The subject of the listener is set in the layout.

## split

more you split, the more detail you can display, but it also increases the resourcepack capacity.

`split: 10`, a total of 10 resources will be created, as shown in the photo below.

![12](https://i.imgur.com/RCK4jbq.png)

## split-type

types: up, down, left, right

they decrease in the direction shown in the photo below.

![68747470733a2f2f692e696d6775722e636f6d2f793070794442362e706e67](https://github.com/toxicity188/BetterHealthBar3/assets/114675706/51d5a57f-9d30-45c1-8add-73aa56c48c54)  

# type: sequence
an animated image.

works with 1 tick per photo.
```
test_gif:
  type: sequence
  files:
    - test/test_00000.png
    - test/test_00001.png
    - test/test_00002.png
    - test/test_00003.png
    - test/test_00004.png
    - test/test_00005.png
    - test/test_00006.png
    - test/test_00007.png
    - test/test_00008.png
    - test/test_00009.png
    - test/test_00010.png
```
can set the duration on a per-frame basis.

The units are ticks and are as follows
```
test_gif:
  type: sequence
  files:
    - test/test_00000.png:4
    - test/test_00001.png
    - test/test_00002.png:2
```
4 ticks, then 1 tick, then 2 ticks, and so on, for a total of 7 ticks.