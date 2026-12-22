# Big Coordinates

Big Coordinates 0.5.32 is a Fabric mod for Minecraft Java Edition 26.4.1. It lets you travel, build, and use commands at extreme Overworld coordinates such as `X = 1e50`. You can walk across region boundaries and return to distant builds after closing the game.

**Back up the entire world before installing or updating.** Rapidly teleporting through hundreds of new regions can queue chunk saves faster than Minecraft can write them. Two singleplayer stress runs exhausted the Java heap and crashed, including one with 6 GB allocated.

## Installation

1. Download the attached `bigcoords-fabric-0.5.32.jar` from GitHub.
2. Set up a Fabric profile for **Minecraft Java Edition 26.4.1** using **Java 25**. The tested loader version is **Fabric Loader 0.20.1**.
3. Download **Fabric API** separately. The tested version is **0.170.0+26.4.1**. Place both JAR files in the Fabric profile's `mods` directory. If you are updating Big Coordinates, replace its old JAR.
4. Launch the Fabric profile. For multiplayer, install the same two JARs on the dedicated server and on each player's client.

## Try it in a new world

Create a Creative world with commands enabled and turn on flight. These commands build a landing pad, take you there, and return you near the world origin. The destination is high above the terrain.

```text
/setblock 1e50 299 0 stone
/tp 1e50 300 0
/tp ~2 ~ ~
/tp 0 100 0
```

On F3, **XYZ** shows your absolute position. **Local** shows the horizontal offset from the center of the current region. The display rounds fractions to three decimal places and abbreviates very long numbers.

Overworld position arguments accept scientific notation and expressions. For example, `/tp x+2 ~ z` moves two blocks east using the current absolute coordinates. The variables `x`, `y`, and `z` refer to the command source. The usual `~` offsets and facing-relative `^` coordinates also work. Large integer coordinates retain their precision; fractional movement within a region still uses Minecraft's local position precision. Y stays within the normal build height.

## Regions, terrain, and saves

Each region covers **1,048,576 by 1,048,576 blocks**. The central region runs from -524,288 through 524,287 on both horizontal axes. It and its eight neighbors use ordinary Overworld coordinates. Farther regions share a pool of **720 storage slots**. When a distant region unloads, another can reuse its slot. Its saved chunks, entities, and points of interest remain in the world archive.

You can visit more than 720 regions over the lifetime of a world. If players or chunk tickets keep a required slot in use, a teleport can wait or fail until the slot becomes available. Crossing a boundary can briefly reload chunks.

Distant terrain uses the old plains noise profile, with terrain at Y 0 through 127 and sea level at Y 63. Try `/tp 12551040 135 0` to see the Far Lands near their onset. The terrain port covers the shape of the land; Minecraft 1.3.2 biome, cave, ore, vegetation, and structure generation are outside its scope. Existing chunks keep their blocks, so different generators or mod versions can leave visible seams.

**When backing up or moving a save, copy the whole world directory.** It includes the slot table `bigcoords-tiles-v2.txt` at the world root and the indexed `bigcoords-region-archive` under `dimensions/minecraft/overworld/`. Keep both with the player data and region files.

The mod can migrate the old far dimension from Big Coordinates 0.2.0. It keeps the original files and stops if a target region conflicts or old region data is present without its address table. If the table is missing, restore it from backup before retrying. Minecraft 1.3.2 save imports and absolute-coordinate portal remapping are unsupported. The extended horizontal coordinate system applies to the Overworld.

## What was tested in 0.5.32

**Dedicated server.** Three separate worlds passed the full write, shutdown, restart, and read sequence with view distance 10 and simulation distance 10. The suite exercises these cases across region boundaries:

- **Commands and storage:** block placement, relative and facing-relative teleports, spawn points, cross-region `/fill`, `/fillbiome`, `/forceload`, and `/clone`, including cloned chest inventories.
- **Building and interaction:** placing and breaking blocks from the opposite side, opening both halves of a double chest, using barrels and shulker boxes, cooking and collecting a furnace result, and respawning at a bed spanning a boundary.
- **Mechanisms:** redstone signals, pistons, comparator output from containers, fluid flow, cobblestone generation, and water turning a lava source into obsidian.
- **Entities and vehicles:** villager trading, hostile targeting and pathfinding, leads, arrows, splash potions, explosions, minecart interactions, and a ridden boat crossing a boundary and accepting the rider's next movement packet.

**Singleplayer persistence.** In a flat world, a player built a 64-block pavilion with a chest in a distant region, visited **10,000 other distinct regions** in one session, and quit in the last one. A new Minecraft process reopened the same world. On returning home, all 64 block states and all 27 chest slots matched. The client showed 19 diamonds, 37 emeralds, one compass, and 11 gold ingots in their original slots. The home region's storage slot had been reused during the trip.

That run used Spectator mode, view distance 2, simulation distance 5, a 6 GB Java heap, and a wait for saving to finish every 40 visits. A visit was counted when the client and integrated server agreed on the player's absolute position. The test verified the loaded home chunk and opened the chest after returning. The save interval describes this test; it is not a guaranteed safe teleport rate.
