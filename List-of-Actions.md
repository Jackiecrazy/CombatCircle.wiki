All actions naturally have a `condition` that determines whether they can trigger and a `repeatable` condition that determines whether the action can trigger multiple times in a single moveset execution.
# Timer Actions
All timer actions have a `max_time` attribute that determines how many ticks the timer action will run for.
### combatcircle:wait
Do nothing for the specified number of ticks. 

Accepts a list of actions under `waiting` that is checked and executed every tick, in order from top to bottom.
### combatcircle:add_velocity
Add a velocity vector to the entity.

Accepts a `direction` vector that determines the direction and force.

Accepts lists of actions 
- under `on_launch` that is checked and executed once at the moment of launch.
- under `tick` that is checked and executed on every tick of action, regardless of whether the entity is airborne.
- under `on_land` that is checked and executed once if the mob touches the ground at any time before the timer action elapses.
### combatcircle:move_to
### combatcircle:project_hitbox
# Instant Actions
### combatcircle:store_number
### combatcircle:store_vector
### combatcircle:store_entity
### combatcircle:debug
### combatcircle:deal_damage
### combatcircle:add_effect
### combatcircle:explode
### combatcircle:look_at
### combatcircle:set_aggressive
### combatcircle:attach_action
### combatcircle:spawn_entity
### combatcircle:jump_to
### combatcircle:add_attribute
### combatcircle:play_particle
### combatcircle:play_sound
### combatcircle:teleport
### combatcircle:swing_arm