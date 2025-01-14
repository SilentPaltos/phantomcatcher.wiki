## Config
Config file allows to control how datapack works
Resource location: `data/phantomcatcher/function/config`

`catch_square_size` - determines how is big catching square of a one phantomcatcher. Just input a radius in chunks. \
0 = no catching \
1 = the chunk where catcher is placed \
2 = area 3x3 around the chunk where catcher is placed \
By default: `3`

`catch_renamed_catchables` - controls whether catcher will be catching renamed entities that can be catched. \
By default: `24000` (one game day)

`charge_period` - determines (in ticks) for how long one phantomcatcher will be getting one charge. \
By default: `24000` (one game day)

## Tags
There is also entity_type tag `#phantomcatcher:catchable` that allows you to control which entities can be caught by phantomcatcher. \
By default there is only `phantom`
