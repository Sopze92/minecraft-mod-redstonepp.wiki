<p align=center>
<img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/logic_operator/icon.webp?raw=true"/><br>
<img width=400px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/logic_operator/states.webp?raw=true"/>
<br>
The <b>Redstone Logic Operator</b> passes two signals through an operator set by the user and outputs the result, using an optional threshold
<hr>

## Crafting
<p align=center><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/logic_operator/recipe.webp?raw=true"/></p>

## Usage
Right-click on the block to cycle the internal strength value upwards, from 0 to 15
<p align=right><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/logic_operator/values.webp?raw=true"/></p>
<br>
Right-click on the block while holding redstone dust on the main hand to cycle through the available operators
<p align=right><img src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/logic_operator/operators.webp?raw=true"/></p>
<br>

- If only the back input is provided, the operator will use the back input as `A` and `C` and the internal value as `B`
- If only the side input is provided, the operator will use the internal value as `A` and the side input as `B` and `C`
- If both inputs are provided, the operator will use the back input as `A` and `C` and the side input as `B`
- If only one input is provided, `T` will be always 0, otherwise the internal value will be used as `T`

(in case both side inputs are provided, the operator will use the one with highest strength)
<br><br>
The available operators and their result are the following:

|Operator|Name|Operation|Description|
|-|-|-|-|
|buf|**Buffer**|A>T|Succeeds if `A` is above `T` (B unused)|
|!|**Not**|!(A>T)|Succeeds if `A` is not above `T` (B unused)|
|&&|**And**|A>T&&B>T`|Succeeds if `A` and `B` are above `T`|
|\|\||**Or**|A>T\|\|B>T`|Succeeds if either _(or both)_ `A` or `B` are above `T`|
|!&&|**Nand**|!(A>T&&B>T)|Succeeds if not both `A` and `B` are above `T`|
|!\|\||**Nor**|!(A>T\|\|B>T)|Succeeds if none of `A` and `B` are above `T`|
|^|**Xor**|A>T!=B>T|Succeeds if only one of `A` and `B` are above `T`|
|!^|**XNor**|A>T==B>T|Succeeds if both of `A` and `B` have the same result testing against `T`|
|im|**Imply**|!(A>T)\|\|B>T|Succeeds if `A` is not above `T`, or `B` is|
|!im|**Nimply**|A>T&&!(B>T)|Succeeds if `A` is above `T` and `B` is not|

If the operation succeeds, the block's screen will produce an amethyst glow and the output will be a signal of `C` strength, otherwise it will output no signal

## Wiring
<p align=center><img width=128px src="https://github.com/Sopze92/minecraft-mod-redstonepp/blob/main/.resources/blocks/logic_operator/wiring.webp?raw=true"/></p>
The <b>Redstone Logic Operator</b> can be connected on its back and both sides, and outputs throught the front

## Analog Signal
A comparator can be used to get the internal value stored in the block by <i>reading</i> it from the <b>Redstone Logic Operator</b> side