### Here you'll find answers to common questions about the plugin.
###### If your question isn't answered here, please head to our [[discord server|Home#:~:text=Discord,support]].  

> [!CAUTION]  
> ###### This wiki page is not finished and may contain false information!
***

#### `Q:` How to enable the creation of WorldSystem worlds asynchronously?
> [!TIP]  
For that, you need to install [[FastAsyncWorldEdit|Installation]] and you need to set `load_worlds_async: true` in [[config.yml|Configuration#load_worlds_async]]

#### `Q:` How to set world templates?
> [!TIP]  
[[Setup world templates|Setup-world-templates]]

#### `Q:` Will not all worlds consume a lot of memory?
> [!TIP]  
No, it will not. Every world gets unloaded and moved to a specific folder when they are empty.  
The RAM usage depends on how many chunks are loaded.  
So if you have one world with many chunks loaded against 5 worlds with not so much chunks loaded, the RAM usage will be equal.

#### `Q:` Will not all worlds consume a lot of disk space?
> [!TIP]  
About 1000 worlds will consume ~38 GB of space.  
If you want, you can enable auto-deleting for old worlds if their use was a long time ago.

#### `Q:` Why should I use WorldSystem? I have PlotMe.
> [!TIP]  
WorldSystem gives the player a world where they can fully live out their creativity, and they are not limited to a 20x20 plot. 
You can also enable the survival mode, so players can't change their gamemode or teleport.