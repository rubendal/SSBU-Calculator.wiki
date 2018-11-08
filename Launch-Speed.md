## Note
This is based on a lot of observations and KB calculations on E3 demo and direct videos, keep in mind that it may not be accurate and it might change when the game releases

## Launch speed formula

### Smash 4 formula

```
KB * 0.03
```

### Possible Smash Ultimate formula

```
KB * 0.035 * (KB / 80)
```

#### Simplified formula

```
(KB ^ 2) * 0.0004375
```

### Data

At first tried to consider it as a linear formula Smash 4 formula but initial launch speed didn't match on some cases (specially high KB ones) and as [posted earlier high KB seemed to use higher multipliers](https://twitter.com/Ruben_dal/status/1027778141983571968), as a result came with an quadratic formula

Then tried to get position of TransN bone using Smash 4 damage animations for reference and grid/launch distance display shown on the training mode footage from the direct for easier distance verification

[[img/ike.png]]

[[img/lucario.png]]

At first didn't use the 0.035 multiplier but some values higher like 0.04 and 0.045, however these caused some issues when using higher values on higher KB launches so based on Marth's Final Smash which is 60% Damage (in this case 48% due to being meter nerfed), 120 BKB/120 KBG decided to use the 0.035 multiplier

[[img/criticalhit.png]]

Here is a graph showcasing how launch speed increases according with KB and comparing it between Smash 4 and Ultimate

[[img/plot.png]]

## Decay

It's still unknown how decay is calculated but tests and calculations point out that it starts with a high value based on KB and it decreases over time until it reaches 0.051 (Smash 4 constant decay value). Doing so it would make low knockback and "balloon knockback" work with the same launch speed formula.

In the case of low knockback the opponent is launched somewhat faster than Smash 4, however it's speed reduces quickly on the first frames of hitstun and switches to Smash 4 decay.

For high knockback the opponent is launched extremely fast (speeds that are only possible on Smash 4 on way higher KB values) then a high decay is applied on the first frames of hitstun until it reaches 0.051 giving the effect of "balloon knockback" a drastic deceleration at the start with that deceleration being reduced over time