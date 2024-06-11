# Basic Info
## Movesets
Mobs may have an arbitrary number of "movesets". Each one represents an attack sequence that it may perform.

Movesets are defined as a series of "timer actions". 
## Timer and Instant Actions
A "timer action" is a special type of "action" that takes time to complete, such as "move towards location" or "jump with velocity". Each timer action includes several points where you may insert more actions to trigger. 

An "instant action" is any action that is not a timer action, and thus takes no time to complete. These include actions such as "apply potion effect" and "explode".
## Conditions, Arguments, and Filters
Actions may have a "condition" before they trigger. Some actions also take conditions as arguments, such as whether explosions should spread fire.

Conditions are statements that resolve to either true or false, such as "is X less than Y" or "is entity alive". Multiple conditions can be combined into a single condition using "and" and "or" conditions.

Actions may also take a series of "arguments". Arguments include numbers, vectors, and entities. Arguments are used to dynamically alter moveset behavior.

Some specific actions or arguments take "filters". These sort lists according to conditions, or completely randomly.
### Storage
Arguments may be stored and loaded. This is useful for applications such as storing an entity's location to teleport to later.