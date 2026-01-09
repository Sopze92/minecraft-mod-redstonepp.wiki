<p align=center>
<img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/pulse/icon.webp?raw=true"/><br>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/pulse/states.webp?raw=true"/>
<br>
The <b>Redstone Pulse</b> repeats the input signal in form of pulses with an interval set by the user
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/pulse/recipe.webp?raw=true"/></p>

## Usage
Right-click on the block to cycle the pulse interval upwards, from 1 to 10
<br>
If the input is greater than 0, it will output a signal with the same strength for 2 ticks (0.1s) with a time separation set by the interval value
<br><br>
The interval timespan based on the value choosen is the following:

|Value|Ticks|Seconds|
|-|-|-|
|1|1|0.05s|
|2|2|0.1s|
|3|3|0.15s|
|4|4|0.2s|
|5|5|0.25s|
|6|10|0.5s|
|7|20|1.0s|
|8|40|2.0s|
|9|50|2.5s|
|10|100|5.0s|

## Wiring
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/pulse/wiring.webp?raw=true"/></p>
The <b>Redstone Pulse</b> can only be connected on its back side, and outputs throught the front