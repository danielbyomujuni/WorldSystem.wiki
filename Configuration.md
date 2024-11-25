###### config.yml
The config.yml is divided into 3 sections: `General`, `Optimisation` and `World`.  
```yml
prefix: '&8[&3WorldSystem&8] &6'
```
You can change the prefix that is displayed before each message from this plugin.  
```yml
worldfolder: 'plugins/WorldSystem/Worlds'
```
Sometimes you don't want the worlds to be saved in your `plugins' folder. This option allows you to change that.  
> [!CAUTION]
> <i>This feature might get removed</i>
```yml
language: en
```
Here you can select a language. The plugin already offers the following languages:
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

You can also create your own language by creating a `mylang.yml` and moving it to the other language files in `plugins/WorldSystem/languages/`.  
After setting your messages, you can set `language: mylang`.  
```yml
need_confirm: true
```
If a confirmation is needed before auto-update.  
> [!IMPORTANT]  
> **The plugin auto updater is broken, so this has no effect.**
```yml
contact_authserver: true
```
Whether WorldSystem should contact the Mojang auth server.  
If set to false, some unknown player names will not be displayed in the ´gui´ or in `/ws info`.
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
Location to which the player is teleported when leaving a WorldSystem world.  
This is usually a lobby or a hub. The `gamemode' has the following options:
- `0` Survival
- `1` Creative
- `2` Adventure
- `3` Spectator
```yml
request_expires: 20
```
Time in seconds until a request expires.