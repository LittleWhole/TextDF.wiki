### Class
 Entity actions perform actions related to entities.
 * Define an entity action using: EntityAction []

### Sign Methods
 * SetItems - Gives an entity item(s) in direct slots. (Item(MainHand), Item(Helmet), Item(Chestplate), Item(Leggings), Item(Boots), Item(OffHand))
 * LaunchProjectile - Launches a projectile from the entity. (Item, Text(Name), Number, Location, Particle(Trail))
 * Teleport - Teleports an entity to the specified location. (Location)
 * TeleportSequence - Teleports an entity through the series of locations. (Location(s), Number(Delay))
 * Remove - Deletes the entity.
 * SetName - Changes the name of the entity. (Text(Name))
 * HideName - Hides the name of the entity.
 * ShowName - Shows the name of the entity.
 * Damage - Damages the mob. (Number(Health))
 * Heal - Heals the mob. (Number(Health))
 * GiveEffect - Gives the mob the specified potion effects. (Potion(s))
 * RemoveEffect - Removes specified potion effects from the mob. (Potions(s))
 * LaunchUp - Launches the entity upwards. (Number)
 * LaunchForward - Launches the entity forward. (Number)
 * LaunchToward - Launches the entity towards a location. (Location, Number)
 * DisguiseAsMob - Disguise the entity as a mob. (Item(Spawn Egg), Text(Name))
 * DisguiseAsPlayer - Disguise the entity as a player. (Text)
 * DisguiseAsBlock - Disguise the entity as a block. (Item(Block), Text(Name), Number(Data))
 * Undisguise - Undisguises the entity.
 * EnableDeathDrops - Enables death loot drops for the entity.
 * DisableDeathDrops - Disables death loot drops for the entity.
 * SetMaxHealth - Sets the maximum health for the entity. (Number(Health))
 * EnableProjCollisions - Allows projectiles to hit the mob.
 * DisableProjCollisions - Prevents projectiles from hitting the mob. 
 * EnableAI - Enables the mob's AI.
 * DisableAI - Disables the mob's AI.
 * SetFire - Sets the entity on fire. (Number(Duration))
 * SetAge - Sets the age of the mob. (Number(Age))
 * Silence - Prevents the entity from making sound.
 * Unsilence - Allows the entity to make sound.
 * DisableGravity - Disables gravity for the entity.
 * EnableGravity - Enables gravity for the entity.
 * SetTarget - Instructs the mob to target another mob or player. (Text(Target))
 * RideEntity - Makes the player ride an entity. (Text)
 * MoveTo - Instructs the mob to move to a location. (Location, Number(Speed))

```javascript
EntityEvent ['MobTakeDamage']
 EntityAction ['Heal'] (Number(20)) <%victim%>;
```