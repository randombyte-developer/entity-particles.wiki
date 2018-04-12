```
blocked-entities=[
    "minecraft:player",
    "minecraft:sheep"
]
particles {
    love {
        display-name="&cLove"
        effects=[
            {
                center-offset {
                    x=0.0
                    y=0.0
                    z=0.0
                }
                # Supported by redstone dust
                color {
                    x=0
                    y=0
                    z=0
                }
                # In ticks(20 ticks = 1 second)
                interval=20
                offset {
                    x=1.0
                    y=1.0
                    z=1.0
                }
                quantity=10
                type="minecraft:heart"
                velocity {
                    x=0.0
                    y=0.3
                    z=0.0
                }
            }
        ]
        glowing=false
        item {
            ContentVersion=1
            Count=1
            ItemType="minecraft:blaze_rod"
            UnsafeDamage=0
        }
        item-description="Right click an entity to apply this effect"
        item-enchanted=true
    }
}
remover-item {
    ContentVersion=1
    Count=1
    ItemType="minecraft:bone"
    UnsafeDamage=0
    UnsafeData {
        HideFlags=1
        display {
            Name="§6Particles remover"
        }
        ench=[
            {
                id=18
                lvl=1
            }
        ]
    }
}

```