An **OR** [[scripting|Scripting]] [[node]] is used to see if either of two conditions are 'true' at any time.

## Inputs
1> **Signal 1**: An incoming signal that moves between 0 and 1  
2> **Signal 2**: An incoming signal that moves between 0 and 1

## Outputs
1> **Output**: 1 only if **either** or **both** incoming signals are _non-zero_.

## Usage
This node is used if you want to check if any _one_ of two things are true, or _both_ are true.

If you have more than two different conditions, you can nest several OR nodes together (where one OR node takes an input from another OR node).

## Examples

### Any Key Collected

If you have two keys in your level, you might want to block the [[Finish]] with a [[Door]] that only opens when the [[Player]] has collected **any** of the keys.

You can get the [[IS ACTIVATED]] from each key and put them into an **OR** node, then connect the output of the **OR** into the [[ACTIVATE]] for the door.

This will then only open the door if the player has collected _either_ or _both_ of the keys.

## See Also

[[AND]]  
[[NOT]]  