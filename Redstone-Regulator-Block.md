<p align=center>
<img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/regulator/icon.webp?raw=true"/><br>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/regulator/states.webp?raw=true"/>
<br>
The <b>Redstone Regulator</b> limits the redstone signal strength by a limit value set by the user 
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/regulator/recipe.webp?raw=true"/></p>

## Usage
Right-click on the block to cycle the signal limit upwards, from 0 to 15
<br>
If the input is lower than the limit, the output will be the same as the input, otherwise the output will be the limit value

## Wiring / Locking
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/regulator/wiring.webp?raw=true"/><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/regulator/lock.webp?raw=true"/></p>
The <b>Redstone Regulator</b> can only be connected on its back side, and outputs throught the front
<br><br>
The <b>Redstone Regulator</b> can be locked by providing a redstone signal on its side via another diode block. When the <b>Redstone Regulator</b> is locked, it On/Off state wont change, and the output signal will remain unchanged even if the input is changed or removed

## Analog Signal
A comparator can be used to get the internal value stored in the block by <i>reading</i> it from the <b>Redstone Regulator</b> side