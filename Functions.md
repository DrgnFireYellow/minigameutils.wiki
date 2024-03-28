## Checkpoint
Arguments: None

Creates a simple pressure plate and command block to set the player's spawnpoint at the users position.

## Voidpit
Arguments: None

Replaces all blocks bellow the user with air.

## Up
Arguments: None

Teleports the user up 10 blocks.

## Tempblock
Arguments: None

Places a glass block at the users position. Useful for placing blocks in the air.

## Barrierwall
Arguments: `height`

Creates a column of barriers at the users position with the height specified.

## Cutscene
Arguments: `startX`, `startY`, `startZ`, `endX`, `endY`, `endZ`, `duration`

Moves the closest player's camera in a smooth transition from the position at `startX`, `startY`, `startZ` to the position at `endX`, `endY`, `endZ` over the course of `duration` ticks.

## Interaction
Arguments: `tag`, `command`

Places an interaction entity at the users position with command blocks where the user is looking to run the specified command when said interaction is right clicked.

## Hologram
Arguments: `text`

Spawns a hologram with the specified text at the users feet.