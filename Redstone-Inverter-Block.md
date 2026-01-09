<p align=center>
<img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/inverter/icon.webp?raw=true"/><br>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/inverter/states.webp?raw=true"/>
<br>
The <b>Redstone Inverter</b> inverts the input signal and outputs it
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/inverter/recipe.webp?raw=true"/></p>

## Usage
It will output the opposite redstone signal strength of whatever the input strength is, which can be seen as just
<br>
`output = 15 - input`
<br>
it will also provide a constant signal of 15 if no input is connected
<br>
This block, as the default redstone torch, can burn down for a few seconds if switched repeteadly in a short amount of time

## Wiring / Locking
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/inverter/wiring.webp?raw=true"/><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/inverter/locked.webp?raw=true"/></p>
The <b>Redstone Inverter</b> can only be connected on its back side, and outputs throught the front
<br><br>
The <b>Redstone Inverter</b> can be locked by providing a redstone signal on its side via another diode block. When the <b>Redstone Inverter</b> is locked, it On/Off state wont change, and the output signal will remain unchanged even if the input is changed or removed