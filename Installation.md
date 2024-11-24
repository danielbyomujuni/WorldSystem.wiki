1. [Download WorldSystem](https://github.com/danielbyomujuni/WorldSystem/releases)
2. [Download FastAsyncWorldEdit](https://intellectualsites.github.io/download/fawe.html) if not already installed
3. Put "WorldSystem.jar" and "FastAsyncWorldEdit.jar" into your <code>plugins</code> folder
4. Reboot the server and WorldEdit will generate all necessary files.

> [!NOTE]
> Version `2.4.20` and higher require **Java 17** to run.  
> Version `2.4.38` and higher require **Java 21** to run.  
> Use `v2.4.12` for **1.12** and below  
> Use `v2.4.20` and higher for **1.13** and above  

> [!WARNING]
> Do not install WorldEdit if you have FAWE installed!  
> **FastAsyncWorldEdit is a direct replacement.**

> [!IMPORTANT]
> WorldEdit does also work with this plugin, but FAWE is recommended.  

## Optional addons
- If you want money/payment options you need to install [Vault](https://www.spigotmc.org/resources/34315)
- If you want to use placeholders you need to install [PlaceholderAPI](https://www.spigotmc.org/resources/6245/)
## Configuration
###### config.yml
The config.yml is devided into 3 sections: `General`, `Optimisation` and `World`.  
```yml
prefix: '&8[&3WorldSystem&8] &6'
```
You can change the prefix which will be shown before each message from this plugin.  
```yml
worldfolder: 'plugins/WorldSystem/Worlds'
```
Sometimes you don't want the worlds to be saved in your `plugins` folder. In this option it can be changed.  
> <i>(This feature might get removed)</i>
```yml
language: en
```
You can set a language here. The plugin already provides following languages:
- `de` Deutsch
- `en` English
- `es` Español
- `fi` Suomen kieli
- `fr` Français
- `hu` Magyar nyelv
- `ja` 日本語 (Nihongo)
- `nl` Nederlands 
- `pl` Polski 
- `ru` Русский язык (Russkiĭ âzyk) 
- `zh` 汉语; 漢語 (Hànyǔ)

However, you can also create your own language by creating a `mylang.yml` and  
move it to the other languagefiles in `plugins/WorldSystem/languages/`.  
After setting your messages you can set `language: mylang`.  
```yml
need_confirm: true
```
If a confirm is needed before auto-update.  
> **The plugin auto updater is broken, so this has no impact**
```yml
contact_authserver: true
```
Whether WorldSystem should contact the Mojang authserver.  
If set to false, some unknown playernames will not be displayed in the ´gui´ or in `/ws info`.
```yml
spawn:
  gamemode: 2
  spawnpoint:
    use_last_location: true
    world: world
    x: 0
    y: 20
    z: 0
    yaw: 0
    pitch: 0
```
Location where you will be teleported when a player leaves a WorldSystem world.  
This is normally a lobby or hub. `gamemode` has following options:
- `0` Survival
- `1` Creative
- `2` Adventure
- `3` Spectator
```yml
request_expires: 20
```
Time in seconds until a request expires.