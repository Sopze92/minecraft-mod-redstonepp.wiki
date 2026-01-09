<p align=center>
<img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/latch/icon.webp?raw=true"/><br>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/latch/states.webp?raw=true"/>
<br>
The <b>Redstone Latch</b> switches its On/Off state every time it gets powered, and retains the input strength
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/latch/recipe.webp?raw=true"/></p>

## Usage
If the input is greater than 0 while this block is Off, it will turn On and start providing a signal of the same strength as the input, to turn it Off again, it requires to cease any input and power it again

## Wiring / Locking
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/latch/wiring.webp?raw=true"/><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/latch/lock.webp?raw=true"/></p>
The <b>Redstone Latch</b> can only be connected on its back side, and outputs throught the front
<br><br>
The <b>Redstone Latch</b> can be locked by providing a redstone signal on its side via another diode block. When the <b>Redstone Latch</b> is locked, neither its powered state and On/Off state will change, and the output signal will remain unchanged even if the input is changed or removed