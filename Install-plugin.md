![스크린샷 2024-05-11 194940](https://github.com/toxicity188/BetterHealthBar3/assets/114675706/abe8f441-6d41-4b86-bf8a-0a46e08989d5)  
First, download jar file in SpigotMC.

![스크린샷 2024-05-11 195509](https://github.com/toxicity188/BetterHealthBar3/assets/114675706/e671fad8-bccc-4155-b5f4-b2d1fa2a2f05)  
Second, put it in your Bukkit/plugins folder.

![스크린샷 2024-05-11 195615](https://github.com/toxicity188/BetterHealthBar3/assets/114675706/b7148b7f-4bd0-4cb3-be6a-39a5125dda7b)  
Done!


# How to Use BetterHealthBar with BetterHud

1. Adjust some options in the BetterHealthBar config.

   ```
   enable-self-host: false

   shaders:
     rendertype_text:
       vsh: false
       fsh: false
   ```

2. Configure additionally for each resourcepack management plugin.

### Oraxen 2.0

   ```
   BetterHealthBar/config.yml
   pack-type: zip
   build-folder: Oraxen/pack/external_packs/bh3
   ```

   ```
   Oraxen/settings.yml
   Pack:
     import:
       external_packs: true
   ```

### ItemsAdder

   ```
   ItemsAdder/config.yml
   resource-pack:
     zip:
       merge_other_plugins_resourcepacks_folders:
       - BetterHealthBar/build
       - BetterHud/build
   ```
