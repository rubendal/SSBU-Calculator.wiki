A lot of stuff depends on damage a hitbox does like are knockback, hitlag, shield damage and shield stun. And there are damage multipliers that change it, however not all of them work the same way.

There are 3 kind of damage multipliers on Smash 4 and most likely on Smash Ultimate so this page will explain them and what they affect


### Understanding the KB formula

Before explaining the damage multipliers lets check the KB formula and it's variables

```
(((((((percent + damage * staleness) / 10 + (((percent + damage * staleness) * baseDamage * (1 - (1 - staleness) * 0.3)) / 20)) * 1.4 * (200 / (weight + 100))) + 18) * (kbg / 100)) + bkb))

percent = Opponent's has before hit
staleness = Stale/Fresh multiplier
weight = Opponent's weight
kbg = Hitbox KBG
bkb = Hitbox BKB

baseDamage = Hitbox base damage
damage = Damage dealt to the opponent

percent + damage = Opponent's % after hit
```

Damage multipliers focus on two variables baseDamage and damage, usually `damage = baseDamage` however some damage multipliers only affect damage and not baseDamage

### Base damage multiplier

This multiplier changes the hitbox base damage directly so both baseDamage and damage variables are affected by the multiplier, it affects KB greatly and affects hitlag, shield damage and shield stun

#### Multipliers
* Aura
* Smash attack charge
* Deep Breathing

### Damage dealt multiplier

This multiplier only changes the damage hitboxes deal to opponents, it doesn't change base damage so it's only applied to the damage variable. It still affects hitlag, shield damage and shield stun

For knockback it doesn't affect it greatly as base damage multipliers, it can be seen as hitting the opponent at `current % - (baseDamage - (baseDamage * multipliers))`

#### Multipliers
* Speed, Buster and Smash Monado Arts
* Short hop aerials

### Damage taken multiplier

This multiplier only affects character hurtboxes and like damage dealt multipliers it's only applied on the damage variable and affects KB the same way. However it doesn't affect shield calculations, so shield damage, shield hitlag and shield stun aren't affected

#### Multipliers
* Jump, Shield and Buster Monado Arts
* Bowser Jr hurtbox damage multipliers
* Deep Breathing damage reduction multiplier
* 1v1 damage multiplier

### Summary

| Multiplier | Variables affected | KB change | Affects hitlag? | Affects shield damage/hitlag/stun? |
| --- | --- | --- | --- | --- |
| Base damage | Base damage and Damage | High | Yes | Yes |
| Damage dealt | Damage | Low | Yes | Yes |
| Damage taken | Damage | Low | Yes (Doesn't affect attacker) | No |