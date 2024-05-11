# Assets

![스크린샷 2024-05-11 201341](https://github.com/toxicity188/BetterHealthBar3/assets/114675706/0f36daac-45af-407d-bd6b-dcf148158314)  
In BetterHealthBar/image folder, you can find default image configuration.

![스크린샷 2024-05-11 201129](https://github.com/toxicity188/BetterHealthBar3/assets/114675706/f9366ddb-f1bf-4ecf-98e6-4e64a96c559f)  
In BetterHealthBar/assets folder, you can find default health bar image.

# Configuration
Image can be defined as 3 type.
- single
- listener
- sequence

### Single
``` yaml
empty:
  file: empty.png
  type: single
```
Single image represents just 1 image like background or icon.

### Listener
``` yaml
first:
  type: listener
  file: first.png
  split-type: left #left, right, up, down
  split: 25 #Fragment amount 
```
Listener image represents a split image by some direction like health bar.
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
