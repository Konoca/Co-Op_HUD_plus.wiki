New callbacks are always being added, if none of the available callbacks fit your needs please let me know by posting an Issue.
Examples of almost all callbacks can be found in `coopHUDplus_compatabilities/`

# Registering a callback
**`void CoopHUDplus.Utils.AddCallback(string ModID, Callback CallbackID, func CallbackFunction, additionalParams...)`**
<br />`additionalParams` refers to optional parameters to pass to the Callback, currently no callback makes use of this.

**`void CoopHUDplus.Utils.AddPriorityCallback(string ModID, Callback CallbackID, number Priority, func CallbackFunction, additionalParams...)`**
<br />Priority functions similarly to official API: https://wofsauge.github.io/IsaacDocs/rep/enums/CallbackPriority.html

## Examples
Take note of how the function definition uses `.` instead of `:`. Using a semicolon will cause the first parameter to not be given to the function.
```
function MyMod.DeleteAllHearts(health, pEntity)
    health.hearts = {}
end

CoopHUDplus.Utils.AddPriorityCallback(MyMod.Name, CoopHUDplus.Callbacks.PRE_HEALTH_RENDER, CallbackPriority.IMPORTANT, MyMod.DeleteAllHearts)
```
or
```
local function DeleteAllHearts(health, pEntity)
    health.hearts = {}
end

CoopHUDplus.Utils.AddPriorityCallback(MyMod.Name, CoopHUDplus.Callbacks.PRE_HEALTH_RENDER, -200, DeleteAllHearts)
```

# POST_PLAYER_RENDER
Called after rendering all player information. 

Provides:
- The Player object containing all information regarding the player
- Vector containing the origin for that player
- Vector containing 1 or -1, -1 meaning the player was rendered with a mirror. E.g. Vector(1, -1) means Player 3 who is in the bottom left.

| Value | Name | Function Args | Optional Args | Return Type |
| ----- | ---- | ------------- | ------------- | ----------- |
| 1 | POST_PLAYER_RENDER | (Player, Edges, EdgeMirrors) | - | void

# PRE_HEALTH_RENDER
Called before rendering a players health. 

Provides:
- The Health object containing all health information regarding the player
- Player Entity (same as Official API)

| Value | Name | Function Args | Optional Args | Return Type |
| ----- | ---- | ------------- | ------------- | ----------- |
| 2 | PRE_HEALTH_RENDER | (Health, PlayerEntity) | - | void