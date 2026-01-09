<p align=center>
<img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/oscillator/icon.webp?raw=true"/><br>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/oscillator/states.webp?raw=true"/>
<br>
The <b>Redstone Oscillator</b> repeats the input signal in form of pulsing sine waves of a duration set by the user
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/oscillator/recipe.webp?raw=true"/></p>

## Usage
Right-click on the block to cycle the wave duration level upwards, from 1 to 8
<br>
If the input is greater than 0, it will generate and output sine waves using the input strength with a duration defined by the level set by the user
<br><br>
The wave duration based on the value choosen is the following:

|Value|Ticks|Seconds|
|-|-|-|
|1|4|0.2s|
|2|5|0.25s|
|3|10|0.5s|
|4|15|0.75s|
|5|20|1.0s|
|6|40|2.0s|
|7|50|2.5s|
|8|100|5.0s|

## Wiring
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/oscillator/wiring.webp?raw=true"/></p>
The <b>Redstone Oscillator</b> can only be connected on its back side, and outputs throught the front