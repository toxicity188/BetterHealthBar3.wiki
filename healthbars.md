```
default_healthbar:
  default: true
  applicable-types: []
  scale:
    x: 0.75
    y: 0.75
    z: 0.75
  triggers:
    - damage
    - look
  groups:
    - default_layout
    - mob_effect_absorption
```

### default
This is an option to set whether to use this health bar as the default.

default: `false`

### triggers
This is an option to set the conditions under which the health bar will be displayed.
***
empty: Does not trigger. It is used for special purposes, such as in APIs.

damage: The health bar will be displayed when the target takes damage.

look: The health bar will be displayed when the target is within the player's line of sight.

move: The health bar will be displayed when the target moves.

### gropus
It is used to group multiple layouts together.