### Class
 Entity events are called every time an entity performs a certain action.
 * Define an entity event using: EntityEvent []

### Sign Methods
 * MobDamageMob - When a mob damages a mob.
 * ProjDamageMob - When a projectile damages a mob.
 * MobKillMob - When a mob kills a mob.
 * ProjKillMob - When a projectile kills a mob.
 * MobTakeDamage - When a mob takes damage.
 * MobDeath  - When a mob dies.

```javascript
EntityEvent ['MobDamageMob']
 PlayerAction ['SendMessage'] ('%damager_entity% damaged %victim_entity%') <%all_player%>;
```
