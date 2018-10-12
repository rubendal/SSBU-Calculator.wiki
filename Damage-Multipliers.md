A lot of stuff depends on damage a hitbox does like are knockback, hitlag, shield damage and shield stun. And there are damage multipliers that change it, however not all of them work the same way.

There are 3 kind of damage multipliers on Smash 4 and most likely on Smash Ultimate so this page will explain them and what they change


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

Damage multipliers focus on two variables baseDamage and damage, usually `damage = baseDamage` however some damage multipliers only change damage and not baseDamage

### Base damage multiplier

This multiplier changes the hitbox base damage directly so both baseDamage and damage variables are multiplied, it changes KB greatly and affects hitlag, shield damage and shield stun

#### Multipliers
* Aura
* Smash attack charge
* Deep Breathing

### Damage dealt multiplier

This multiplier only changes the damage hitboxes deal to opponents, it doesn't alter base damage so it's only applied to the damage variable. It still affects hitlag, shield damage and shield stun

For knockback the change done by this multiplier isn't as drastic as base damage multipliers, it can be seen as hitting the opponent at `current % - (baseDamage - (baseDamage * multipliers))`

#### Multipliers
* Speed, Buster and Smash Monado Arts
* Short hop aerials

### Damage taken multiplier

This multiplier is applied on character hurtboxes and it only changes the damage variable. The change done to KB is the same as damage dealt multipliers. However it only changes character's hitlag received (attacker's hitlag is unchanged) and doesn't affect shield calculations, such as shield damage, shield hitlag and shield stun

#### Multipliers
* Jump, Shield and Buster Monado Arts
* Bowser Jr hurtbox damage multipliers
* Deep Breathing damage reduction multiplier
* 1v1 damage multiplier

### Summary

| Multiplier | Variables | KB change | Affects hitlag? | Affects shield damage/hitlag/stun? |
| --- | --- | --- | --- | --- |
| Base damage | Base damage and Damage | High | Yes | Yes |
| Damage dealt | Damage | Low | Yes | Yes |
| Damage taken | Damage | Low | Yes (Doesn't affect attacker) | No |