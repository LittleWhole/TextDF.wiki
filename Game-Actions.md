### Class
 Game actions perform actions related to the plot and **everyone** on it.
 * Define a game action using: GameAction []

### Sign Methods
 * SpawnMob - Spawns a mob. (Item(Spawn Egg), Location, (Number(Health)), Text(Name), Potions, Item(MainHand), Item(Helmet), Item(Chestplate), Item(Leggings), Item(Boots), Item(OffHand))
 * SpawnItem - Spawns an item. (Item, Location, Text(Name))
 * LaunchFirework - Spawns a firework rocket. (Item(Firework), Location, Text(Name))
 * SpawnTNT - Spawns primed TNT. (Location, Number(Power (0 - 4)), Number(Fuse))
 * SpawnVehicle - Spawns a vehicle. (Item(vehicle), Location, Text(Name), Number(Max speed))
 * SpawnXPOrb - Spawns an experience orb. (Location, Number(Experience amount), Text(Name))
 * Wait - Pauses code reading for a certain period of time. (Number(Ticks))
 * StartLoop - Activates the loop.
 * StopLoop - Deactivates the loop.
 * CancelEvent - Cancels the current event.
 * SetBlock - Sets the block at a location or between 2 locations. (Item(Block), Location(Location 1), Location(Location 2), Number(Block data))
 * BreakBlock - Breaks a block. (Location)
 * CopyBlocks - Copies a region of blocks. (Location(Region location 1), Location(Region location 2), Location(Origin), Location(Origin 2))
 * FillHolder - Fills a container with items. (Location, Item(s))
 * EmptyHolder - Empties a container. (Location)
 * ChangeSign - Changes a line of text on a sign. (Location, Number(Line number (1 - 4)), Text(Line text))
 * EnableBlockDrops - Enables item dropping from broken blocks.
 * DisableBlockDrops - Disables item dropping from broken blocks.
 * ShowScoreboard - Enables the scoreboard.
 * HideScoreboard - Disables the scoreboard.
 * SetObjective - Sets the scoreboards name. (Text(Name (1 - 32 characters)))
 * SetScore - Sets a score on the scoreboard. (Text(Score name (1 - 32 characters)), Number (Score))
 * RemoveScore - Removes a score on the scoreboard - (Text(Score name))
 * ClearScoreboard - Removes all scores from the scoreboard.
 * CreateHologram - Creates a hologram. (Location, Text)
 * RemoveHologram - Removes a hologram. (Location, Text)
 * CreateExplosion - Creates an explosion. (Location, Number(Power (0 - 4)))
 * FireworkEffect - Creates a firework explosion. (Item(Firework), Location)
 * Particle - Plays a particle effect. (Particle, Location)
 * ParticleLine - Plays a particle effect between 2 locations. (Particle, Location(Start), Location(End))
 * ParticleRay - Plays a particle effect starting at a location. (Particle, Location, Number(Length))
 * ParticlePath - Plays a particle effect along a path. (Particle, Locations)
 * ParticleCircle - Plays a particle effect around a circle. (Particle, Location(Center), Number(Diameter))
 * ParticleSphere - Plays a particle effect around a sphere. (Particle, Location(Center), Number(Diameter))
 * ParticleCluster - Plays a particle effect in a cluster. (Particle, Location(Center), Number(Size), Number(Density))
 * ParticleSpiral - Plays a particle effect in a spiral. (Particle, Location(Base), Number(Length), Number(Diameter))
 * AnimatedParticleLine - Plays an animated particle effect in a line. (Particle, Location(Start), Location(End), Number(Duration))
 * AnimatedParticleCircle - Plays an animated particle effect around a circle. (Particle, Location(Center), Number(Diameter), Number(Duration))
 * AnimatedParticleSpiral - Plays an animated particle effect around a spiral. (Particle, Location(Base), Number(Length), Number(Diameter), Number(Duration))

```javascript
PlayerEvent ['Join']
 GameAction ['StartLoop']
```