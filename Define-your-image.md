depends on whether the image is a single or listener.

single is used to simply place an image and is universal.

listener is used to create a variable bar, such as health.


- [type: single](https://github.com/toxicity188/BetterHud/wiki/images#type-single)
- [type: listener](https://github.com/toxicity188/BetterHud/wiki/images#type-listener)
  - [split](https://github.com/toxicity188/BetterHud/wiki/images#split)
  - [split-type](https://github.com/toxicity188/BetterHud/wiki/images#split-type)
  - [class (default)](https://github.com/toxicity188/BetterHud/wiki/images#class-default)
  - [class (compatible)](https://github.com/toxicity188/BetterHud/wiki/images#class-compatible)
- [type: sequence](https://github.com/toxicity188/BetterHud/wiki/images#type-sequence)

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
health_bar:
  type: listener
  file: "example.png"
  split: 10
  split-type: up
  setting:
    listener:
      class: health
```

## split

more you split, the more detail you can display, but it also increases the resourcepack capacity.

`split: 10`, a total of 10 resources will be created, as shown in the photo below.

![12](https://i.imgur.com/RCK4jbq.png)

## split-type

types: up, down, left, right, circle, reverse_circle

they decrease in the direction shown in the photo below.

![68747470733a2f2f692e696d6775722e636f6d2f52434b346a62712e706e67](https://github.com/toxicity188/BetterHealthBar3/assets/114675706/4af274c8-c812-41c5-8183-f718b8c265b1)  
![68747470733a2f2f692e696d6775722e636f6d2f793070794442362e706e67](https://github.com/toxicity188/BetterHealthBar3/assets/114675706/51d5a57f-9d30-45c1-8add-73aa56c48c54)  

### Sequence
``` yaml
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
Sequence image represents animated image.
