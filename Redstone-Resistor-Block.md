<p align=center>
<img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/resistor/icon.webp?raw=true"/><br>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/resistor/states.webp?raw=true"/>
<br>
The <b>Redstone Resistor</b> decrements the redstone signal strength by an amount set by the user 
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/resistor/recipe.webp?raw=true"/></p>

## Usage
Right-click on the block to cycle the signal decrement upwards, from 0 to 15
<br>
If the input is greater than 0, the output will be the input minus the value stored by the block <i>(with a lower limit of 0)</i>

## Wiring / Locking
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/resistor/wiring.webp?raw=true"/><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/resistor/lock.webp?raw=true"/></p>
The <b>Redstone Resistor</b> can only be connected on its back side, and outputs throught the front
<br><br>
The <b>Redstone Resistor</b> can be locked by providing a redstone signal on its side via another diode block. When the <b>Redstone Resistor</b> is locked, it On/Off state wont change, and the output signal will remain unchanged even if the input is changed or removed

## Analog Signal
A comparator can be used to get the internal value stored in the block by <i>reading</i> it from the <b>Redstone Regulator</b> side