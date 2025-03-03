This plugin operates based on a resource pack, so related settings are required.

Before starting, please set `enable-self-host` to `false`
***
Please check the following content in `BetterHealthBar/config.yml`:
```
pack-type: folder  
build-folder: "BetterHealthBar/build"  
```
If you are using Nexo, set `pack-type` to `none`.

This allows the pack to be automatically merged when reloading Nexo.

If you do not want automatic merging, change `pack-type` to `zip` and set build-folder as follows:
```
build-folder: Nexo/pack/external_packs/betterhealthbar3  
```
Run the `/hb` command in-game and reapply the resourcepack to apply the changes.

If you are not using Nexo, the resource pack will be generated in the build-folder location. merge it manually.


***
To make the shader visible to players while active, set `use-core-shaders` to `false`



For better performance, it is recommended to keep it true.
![](https://i.imgur.com/rkV82bO.png)
