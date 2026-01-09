<p align=center>
<img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/delay/icon.webp?raw=true"/><br>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/delay/states.webp?raw=true"/>
<br>
The <b>Redstone Delay</b> holds the redstone signal by an amount of time set by the user
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/delay/recipe.webp?raw=true"/></p>

## Usage
Right-click on the block to cycle the holding level value upwards, from 1 to 7
<br>
It works exactly as the default redstone repeater, but its holding times are way longer
<br><br>
The time it holds the signal based on the lever position is the following:

|Value|Ticks|Seconds|
|-|-|-|
|1|5|0.25s|
|2|10|0.5s|
|3|15|0.75s|
|4|20|1.0s|
|5|30|1.5s|
|6|40|2.0s|
|7|80|4.0s|

## Wiring / Locking
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/delay/wiring.webp?raw=true"/><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/delay/lock.webp?raw=true"/></p>
The <b>Redstone Delay</b> can only be connected on its back side, and outputs throught the front
<br><br>
The <b>Redstone Delay</b> can be locked by providing a redstone signal on its side via another diode block. When the <b>Redstone Coil</b> is locked, it On/Off state wont change, and the output signal will remain unchanged even if the input is changed or removed