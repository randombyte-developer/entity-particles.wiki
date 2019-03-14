Note: `/ep` and `/particles` are aliases for `/entityParticles`

## Normal commands

Command | Permission | Description
--- | --- | ---
`/ep newConfig <id>` | `entity-particles.new-config` | Generates a new config node for a particle with the given `id`
`/ep give [player] <id>` | `entity-particles.give` | Gives the player or yourself the specified particle effect item
`/ep removeritem give [player]` | `entity-particles.remover-item.give` | Gives the player or yourself the remover item

## Internal commands:

Command | Permission | Description
--- | --- | ---
`/ep set <worldUUID> <entityUUID> <particleID>` | `entity-particles.set` | Sets the specified particle effect on the entity in the given world. This command is used by the plugin itself and can be used by other plugins/admins/command-blocks,