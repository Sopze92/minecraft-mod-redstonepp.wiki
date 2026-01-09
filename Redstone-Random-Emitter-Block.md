<p align=center>
<img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/random_emitter/icon.webp?raw=true"/><br>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/random_emitter/states.webp?raw=true"/>
<br>
The <b>Redstone Random Emitter</b> randomly provides a signal of also a random strength using a rate set by the user or by the world
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/random_emitter/recipe.webp?raw=true"/></p>

## Usage
When powered, you can right-click on the block to cycle the rate length upwards, it has 8 possible rates
<br>
The rate of the random signal will be defined by the position of the lever, which is set by the user <i>(if powered)</i>, or by the world's random tick rate <i>(if unpowered)</i>
<br><br>
The max time it can take to provide a signal based on the selected rate are the following:

|Rate|Ticks|Seconds|
|-|-|-|
|1|16|0.8s|
|2|64|3.2s|
|3|144|7.2s|
|4|256|12.8s|
|5|400|20.0s|
|6|576|28.8s|
|7|784|39.2s|
|8|1024|51.0s|

## Wiring
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/random_emitter/wiring.webp?raw=true"/></p>
The <b>Redstone Random Emitter</b> can only be connected on its back side, and outputs throught the front
