<p align=center>
<img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/coil/icon.webp?raw=true"/><br>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/coil/states.webp?raw=true"/>
<br>
The <b>Redstone Coil</b> increments the redstone signal strength by an amount set by the user 
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/coil/recipe.webp?raw=true"/></p>

## Usage
Right-click on the block to cycle the signal increment upwards, from 0 to 15
<br>
If the input is greater than 0, the output will be the input plus the value stored by the block <i>(limited to 15 as any other redstone signal)</i>

## Wiring / Locking
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/coil/wiring.webp?raw=true"/><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/coil/lock.webp?raw=true"/></p>
The <b>Redstone Coil</b> can only be connected on its back side, and outputs throught the front
<br><br>
The <b>Redstone Coil</b> can be locked by providing a redstone signal on its side via another diode block. When the <b>Redstone Coil</b> is locked, it On/Off state wont change, and the output signal will remain unchanged even if the input is changed or removed

## Analog Signal
A comparator can be used to get the internal value stored in the block by <i>reading</i> it from the <b>Redstone Coil</b> side