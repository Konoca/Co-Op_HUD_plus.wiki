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
function MyMod.DeleteAllHearts(hearts, _, _)
    for i = 1, #hearts, 1 do
        hearts[i] = nil
    end
end

CoopHUDplus.Utils.AddPriorityCallback(MyMod.Name, CoopHUDplus.Callbacks.PRE_HEALTH_RENDER, CallbackPriority.IMPORTANT, MyMod.DeleteAllHearts)
```
or
```
local function DeleteAllHearts(hearts, _, _)
    for i = 1, #hearts, 1 do
        hearts[i] = nil
    end
end

CoopHUDplus.Utils.AddPriorityCallback(MyMod.Name, CoopHUDplus.Callbacks.PRE_HEALTH_RENDER, -200, DeleteAllHearts)
```

# POST_PLAYER_RENDER
Called after rendering all player information. 

| Value | Name | Function Args | Optional Args | Return Type |
| ----- | ---- | ------------- | ------------- | ----------- |
| 1 | POST_PLAYER_RENDER | (player_entity, player_number, edges, edge_multipliers) | - | void

# PRE_HEALTH_RENDER
Called before rendering a players health. 

| Value | Name | Function Args | Optional Args | Return Type |
| ----- | ---- | ------------- | ------------- | ----------- |
| 2 | PRE_HEALTH_RENDER | (hearts, player_entity, player_number) | - | void

# PRE_MISC_RENDER
Called before rendering pickups, difficulty icon, and greed waves / machine jam percentage. 

| Value | Name | Function Args | Optional Args | Return Type |
| ----- | ---- | ------------- | ------------- | ----------- |
| 3 | PRE_MISC_RENDER | (pickups, map, difficulty, greedJam) | - | void

# PRE_STATS_RENDER
Called before rendering a players stats. 

| Value | Name | Function Args | Optional Args | Return Type |
| ----- | ---- | ------------- | ------------- | ----------- |
| 4 | PRE_STATS_RENDER | (stats, player_entity, player_number) | - | void

# POST_HUD_RENDER
Called after rendering the entire HUD. 

| Value | Name | Function Args | Optional Args | Return Type |
| ----- | ---- | ------------- | ------------- | ----------- |
| 5 | POST_HUD_RENDER | (screen_size, screen_center) | - | void