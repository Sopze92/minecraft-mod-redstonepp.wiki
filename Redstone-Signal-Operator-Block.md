<p align=center>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/signal_operator/states.webp?raw=true"/>
<br>
The <b>Redstone Signal Operator</b> passes two signal strengths through an operator set by the user and outputs the result
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/signal_operator/recipe.webp?raw=true"/></p>

## Usage
Right-click on the block to cycle the internal strength value upwards, from 0 to 15
<p align=right><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/signal_operator/values.webp?raw=true"/></p>
<br>
Right-click on the block while holding redstone dust on the main hand to cycle through the available operators
<p align=right><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/signal_operator/operators.webp?raw=true"/></p>
<br>

- If only the back input is provided, the operator will use the back input as `A` and `C` and the internal value as `B`
- If only the side input is provided, the operator will use the internal value as `A` and the side input as `B` and `C`
- If both inputs are provided, the operator will use the back input as `A` and `C` and the side input as `B` <i>(ignoring the internal value)</i>

(in case both side inputs are provided, the operator will use the one with highest strength)
<br><br>
The available operators and their result are the following:

|Operator|Name|Operation|Description|
|-|-|-|-|
|==|Equal|A==B|Outputs C if A's strength is equal to B's, 0 otherwise|
|!=|Not Equal|A!=B|Outputs C if A's strength is not equal to B's, 0 otherwise|
|>|Greater|A>B|Outputs C if A's strength is greater than B's, 0 otherwise|
|>=|Greater or Equal|A>=B|Outputs C if A's strength is greater or equal to B's, 0 otherwise|
|<|Less|A<B|Outputs C if A's strength is less than B's, 0 otherwise|
|<=|Less or Equal|A<=B|Outputs C if A's strength is lessor equal to B's, 0 otherwise|

If the operation succeeds, the block's screen will produce an amethyst glow

## Wiring
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/signal_operator/wiring.webp?raw=true"/></p>
The <b>Redstone Signal Operator</b> can be connected on its back and both sides, and outputs throught the front

## Analog Signal
A comparator can be used to get the internal value stored in the block by <i>reading</i> it from the <b>Redstone Signal Operator</b> side