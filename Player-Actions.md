### Class
 Player actions perform actions related to players.
 * Define a player action using: PlayerAction []

### Sign Methods
 * GiveItem - Give a player an item(s). (Item(s))
 * SetItem - Give a player an item(s) in direct slots. (Item(s))
 * SetArmor - Equips the set of armor to the player. (Item(Helmet), Item(Chestplate), Item(Leggings), Item(Boots))
 * SetOffHand - Sets an item in the player's offhand. (Item)
 * RemoveItem - Removes an item(s) from the player's inventory. (Item(s))
 * ClearInventory - Clears the player inventory.
 * ShowMenu - Opens an inventory menu. (Item(s));
 * CloseMenu - Closes an open inventory menu.
 * ExpandMenu - Expands an open inventory menu. (Item(s))
 * SaveInventory - Saves the player's inventory to a stored value.
 * LoadInventory - Loads the player's inventory from a stored value.
 * SetSlot - Sets the player's currently selected slot. (Number(1-9 Slot))
 * GiveRandomItem - Gives a player a random item. (Item(s))
 * SendMessage - Sends a message to the targeted player. (Text)
 * SendDialogue - Sends a series of messages to the targeted player. (Text, Number(Delay))
 * SendHover - Sends a message with hover text. (Text(Message), Text(Hover Text))
 * ClearChat - Clears the players chat.
 * Sound - Plays a sound effect to the targeted player. (Sound, Number(Pitch), Location)
 * SoundSequence - Plays a series of sounds to the targeted player. (Sound, Number(Delay), Location)
 * StopSound - Stops all sounds being played to the targeted player.
 * Particle - Shows a particle effect to the targeted player. (Particle, Location, Number(Count))
 * Title - Sends a title to the targeted player. (Text(Title), Text(Sub-title), Number(Duration), Number(Fade-in), Number(Fade-out))
 * ChatTag - Sets the player's chat tag. (Text)
 * BossBar - Adds a boss health bar to the player's HUD. (Text, Number(Health), Item(Wool Color))
 * ClearBoosBar - Removes all boss bars on the player's HUD.
 * ActionBar - Sends a message to the player's action bar. (Text)
 * ChatColor - Sets the player's chat color.
 * Teleport - Teleports a player to the specified location. (Location)
 * RandomTeleport - Teleports a player to a random location. (Location(s))
 * TeleportSequence - Teleports a player through the series of locations. (Location(s), Number(Delay))
 * LaunchUp - Launches the player upwards. (Number)
 * LaunchForward - Launches the player forward. (Number)
 * LaunchToward - Launches the player towards a location. (Location, Number)
 * RideEntity - Makes the player ride an entity. (Text)
 * LaunchProjectile - Launches a projectile from the player. (Item, Text(Name), Number, Location, Particle(Trail))
 * RemoveArrows - Removes all arrows in the players body.
 * DisguiseAsMob - Disguise the player as a mob. (Item(Spawn Egg), Text(Name))
 * DisguiseAsPlayer - Disguise the player as a player. (Text)
 * DisguiseAsBlock - Disguise the player as a block. (Item(Block), Text(Name), Number(Data))
 * Undisguise - Undisguises the player.
 * HideDisguise - Hides the players disguise from themself.
 * RollBack - Rollback the player's block changes.
 * AutoRespawn - Respawns a dead player.
 * Kick - Kicks the player from the plot.
 * RewardDFC - Rewards the player with DFC.
 * Damage - Damages the player. (Number(Health))
 * Heal - Heals the player. (Number(Health))
 * GiveEffect - Gives the player the specified potion effects. (Potion(s))
 * RemoveAllEffects - Removes all potion effects from the player.
 * RemoveEffect - Removes specified potion effects from the player. (Potions(s))
 * SetXPLevel - Sets the player's experience level. (Number(Level))
 * SetXPProg - Sets the player's experience progress bar to a percent. (Number(Percent (0 - 100)))
 * SetFood - Sets the player's food level. (Number(Hunger Level (1 - 20)))
 * SetSaturation - Sets the player's saturation level. (Number(Saturation Level (1-20)))
 * SetMaxHealth - Sets the maximum health for the player. (Number(Health))
 * SetAttackSpeed - Sets the selected player's attack speed. (Number(Speed))
 * SetFire - Sets the player on fire. (Number(Duration))
 * SetFlightSpeed - Sets the player's flight speed. (Number(Percent (0 - 1000)))
 * SetWalkSpeed - Sets the player's walking speed. (Number(Percent (0 - 500)))
 * EnablePVP - Allows the player to engage in combat.
 * DisablePVP - Prevents the player from engaging in combat.
 * SetTime - Sets the time of day for the player. (Number(Time (0 - 24,000)))
 * EnableFlight - Allows the player to fly.
 * DisableFlight - Prevents the player from flying.
 * AllowItemDrops - Allows the player to drop items.
 * DisableItemDrops - Prevents the player from dropping items.
 * KeepItems - The player will keep their inventory on death.
 * LoseItems - The player will loose their inventory on death.
 * SetWeatherClear - Sets the weather for the player to clear.
 * SetWeatherDownfall - Sets the weather for the player to downfall.
 * EnableProjCollisions - Allows projectiles to hit the player.
 * DisableProjCollisions - Prevents projectiles from hitting the player.
 * EnableNaturalRegen - Allows the player to regenerate health naturally.
 * DisableNaturalRegen - Prevents the player from regenerating health naturally.
 * AllowBlockInteractions - Allows the player to interact with blocks. (Items(Blocks to enable.))
 * DisableBlockInteractions - Prevents the player from interacting with blocks.
 * EnableDeathDrops - The player's inventory will drop on the ground on death.
 * DisableDeathDrops - The player's inventory won't drop on the ground on death.
 * SetAdventureMode - Sets the player's gamemode to adventure.
 * SetSurvivalMode - Sets the selected player's gamemode to survival.

```javascript
PlayerAction ['Join']
 PlayerAction ['SendMessage'] ('%default% joined.') <%all%>;
```