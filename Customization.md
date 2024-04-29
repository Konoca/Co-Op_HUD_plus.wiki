If you don't want to use [Mod Config Menu](https://steamcommunity.com/sharedfiles/filedetails/?id=2681875787), you can directly edit the config file `coopHUDplus_config.lua` and then running the command `coopHUDplus_reset` in the developer console.

***

# General Settings
```
{
    -- Whether to disable to HUD
    disable = bool,

    -- HUD Offset
    offset = Vector,

    -- Additional offset to apply to Players 2 and 4 (X) and Players 3 and 4 (Y)
    mirrored_extra_offset = Vector,

    -- Position to render twin information (Esau)
    twin_pos = Vector,

    -- Enable/Disable keybind to toggle between Co-Op HUD+ and the Default HUD
    enable_toggle_hud = bool,

    -- Enable/Disable built-in player tinting to differentiate between players
    player_colors = bool,
}
```

# Active Items
```
{
    active_item = {
        -- Additional offset to apply to Book of Virtues and Book of Belial sprites
        book_correction_offset = Vector,

        -- Enable/Disable outline for BoV and BoB when fully charged
        book_charge_outline = bool,

        -- Currently selected Active Item
        [0] = {
            -- Position to render Active Item sprite
            pos = Vector,

            chargebar = {
                -- Position to render Active Item Chargebar sprite
                pos = Vector,

                -- Enable/Disable forcing Chargebar sprite to always render on the right side of the Active Item
                stay_on_right = bool,

                -- Enable/Disable rendering Chargebar sprite
                display = bool,
            },

            -- Scale of Active Item and Chargebar sprites
            scale = Vector,
        },

        -- Additional Active Item (if able to carry 2)
        [1] = {
            -- Same as previous
            ...
        },
}
```

# Trinkets
```
{
    trinket = {
        -- Trinket in slot 1
        [0] = {
            -- Position to render Trinket sprite
            pos = Vector,

            -- Scale of Trinket sprite
            scale = Vector,
        },
        -- Trinket in slot 2
        [1] = {
            -- Same as previous
        },
    },
}
```

# Pocket Items
```
{
    pocket = {
        -- Pocket Item in slot 1
        [0] = {
            -- Position to render Pocket Item sprite
            pos = Vector,

            -- Scale of Pocket Item sprite
            scale = Vector,
        },

        -- Pocket Item in slot 2
        [1] = {
            -- Same as slot 1
        },

        -- Pocket Item in slot 3
        [2] = {
            -- Same as slot 1
        },

        -- Pocket Item in slot 4
        [3] = {
            -- Same as slot 1
        },

        text = {
            -- Enable/Disable rendering Pocket Item name
            display = bool,

            -- Position to render Pocket Item name
            pos = Vector,

            -- Scale of Pocket Item name
            scale = Vector,
        },
        chargebar = {
            -- Enable/Disable rendering Pocket Active Item Chargebar
            display = bool,

            -- Enable/Disable forcing Chargebar sprite to always render on the right side of the Pocket Active Item
            stay_on_right = bool,

            -- Position to render Pocket Active Item Chargebar Sprite (in relation to the position of the Item Sprite)
            pos = Vector,

            -- Scale of Chargebar Sprite
            scale = Vector,
        }
    },
}
```

# Health
```
{
    health = {
        hearts_per_row = number,
        space_between_hearts = number,
        space_between_rows = number,

        -- Position to begin rendering Heart sprites
        pos = Vector,

        -- Enable/Disable ignoring Curse of the Blind, allowing hearts to be displayed even when they are hidden
        ignore_curse = bool,
    },
}
```

# Stats
```
{
    stats = {
        -- Initial position to render stat sprites
        pos = Vector,

        -- Offset to apply to each sprite to decide where to place the next one
        offset = Vector,

        -- Scale of all stat sprites
        scale = Vector,

        -- Additional offset to apply to Players 2 and 4 (X) and Players 3 and 4 (Y)
        mirrored_offset = Vector,

        text = {
            -- Initial position to render stat text
            pos = Vector,

            -- Offset to apply to each stat to decide where to place the next one
            offset = Vector,

            -- Additional offset to apply to Players 2 and 4 (X) and Players 3 and 4 (Y)
            mirrored_offset = Vector,

            -- Offset to determine where to render Players 3 and 4 stats in relation to Players 1 and 2 respectively
            lowered_offset = Vector,

            -- Scale of stat text
            scale = Vector,

            -- Offset to determine where to render twin stat text (Esau)
            twin_offset = Vector,

            -- Enable/Disable color coding stats
            colors = bool,
        },
    },
}
```

# Misc
```
{
    misc = {
        pickups = {
            pos = Vector,
            scale = Vector,
            offset = Vector,
            center_anchor = bool,
            bottom_anchor = true,
        },
        difficulty = {
            pos = Vector,
            scale = Vector,
            display = bool,
            greed_wave_offset = Vector,
        },
        greed_machine = {
            pos = Vector,
            scale = Vector,
            text_offset = Vector,
        },
        text = {
            offset = Vector,
            scale = Vector,
        }
    },
}
```

# Inventory
```
{
    inventory = {
        pos = Vector,
        spacing = Vector,
        ignore_curse = bool,
        result_pos = Vector,
    },
}
```