# Weapons
Default weapon damage, attack speed, recipes, usage of the item and whether the item is fireproof or not can be changed in the config. There is also a config line named prioritize_off_hand_shield_over_weapon which is false by default. Setting it to true will prioritize using the shield in the off hand instead of the custom weapon in main hand, like Nightfall obliterate right-click ability.

The weapons have sometimes shared, but mostly unique abilities that are stated in the tooltip of the weapons. Many of their abilities, cooldowns and damage scale off of enchants the weapons have. Calculations under use certain variables with definition written here:
- "damage_enchant_level" means the **_level_** of the damage applied, namely Sharpness, Smite and Bane of Arthropods
- "bonus_enchant_damage" refers to the bonus damage applied by the damage enchants if the targets are of the right entity group, such as Smite against Undead, Bane of Arthropods against spiders etc. This leads to bigger numbers up to 12 compared to "damage_enchant_level" which is max 5.

## Bloodthirster
![bloodthirster](https://user-images.githubusercontent.com/125290169/218556869-4e5cafc8-e698-4b5d-ae33-d6718599584e.png)

Based on the weapon from League of Legends, it is a sword made out of [Demon Hearts](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Items,-Blocks-&-Ores#crimson-ingots), which can be dropped by the [Withered Demons](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#withered-demon).
`Damage: 8` `Attack Speed: 1.6`
- **Life Steal**: Heal `2 + ceil(x / 2) = 5 at max level` where `x = damage_enchant_level` if the item is not on cooldown, then set it on cooldown.
- **Overheal**: At full health, gain Absorption `(1 if healing <= 0 else healing - 4) = 2 at max level` if the item is not on cooldown, then set it on cooldown.

**Repaired with:** Crimson Ingots

## Bluemoon Greatsword/Shortsword
![bluemoon_greatsword](https://user-images.githubusercontent.com/125290169/218557256-c76325e4-69b1-4b57-a5b6-79c4527ea8b5.png)
![bluemoon_shortsword](https://user-images.githubusercontent.com/125290169/218557264-2e63b6ad-015e-40de-9229-2882be0c8832.png)

Based on the weapon from Dark Souls 2. It is a key ingredient in creating the Moonlight Greatsword/Shortsword.
- **Greatsword**: `Damage: 8` `Attack speed: 1.2`
    - Attacking mobs grants stacks of _potential_. At max stacks, the color of the sword changes, and it can then be used to shoot out a Moonlight Projectile, consuming all stacks.
- **Shortsword**: `Damage: 7` `Attack speed: 1.6`
    - Attack to shoot out a small Moonlight Projectile, with longer cooldown compared to the Moonlight Shortsword.

**Repaired with:** Verglas or Moonstone

## Comet Spear
![comet_spear](https://user-images.githubusercontent.com/125290169/218557777-229e7ab5-0420-4b96-b4f6-611087e573c7.png)

Based on the weapon of Pantheon from League of Legends. You can use it to throw comet spears at enemies. `Damage: 8` `Attack speed: 1.4`
- **Grand Skyfall**: Use in off-hand to fly far in a direction and grant yourself [Calculated Fall](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#calculated-fall). Upon landing, create a shock-wave with radius, knockup and damage based on distance fallen. `Radius: x / 5` `Knockup: x / 35` `Damage: 10 + x / 5` where `x = fall_distance`. The flight distance is increased by `damage_enchant_level`.
- **Infinity**: Item is not lost when thrown.
- **Mortal Will**: Throw spear damage is **doubled** against enemies with only `20%` health left.

**Repaired with:** Verglas or Moonstone

## Crucible Sword
![crucible_sword](https://user-images.githubusercontent.com/125290169/231572856-bbfe1180-b68a-43e7-be16-6f09d5e662b8.png)

Based on the weapon from the Doom franchise. `Damage: 9` `Attack speed: 1.6`
- **Raw Hell Energy**: When not on cooldown, the next attack deals `30` damage. After that, the weapon is set on cooldown for `300 - x * 20 ticks (= 15 - x seconds)` where `x = damage_enchant_level`.

**Repaired with:** Verglas or Moonstone

## Darkin Blade
![darkin_blade](https://user-images.githubusercontent.com/125290169/218558285-8957c330-7770-432d-8332-5a3963c60892.png)

Based on the weapon used by Aatrox from League of Legends. `Damage: 11` `Attack speed: 1`
- **Omnivamp**: Heal `2 + ceil(x / 2) = 5 at max level` post hit, or `1 + ceil(x / 2)` from abilities if the item is not on cooldown, where `x = damage_enchant_level`, then set it on cooldown.
- **Sword Decimation**: Use to launch yourself in a direction and grant yourself [Calculated Fall](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#calculated-fall). Upon landing, create a shock-wave with radius, knockup and damage based on distance fallen. `Radius: 3 + 1.75 * x / 10` `Knockup: x / 25` `Damage: 12 + x / 5` where `x = fall_distance`. You can fast right click to quickly smash the ground. **Omnivamp** will make you heal from the damage.
- **Ultra Heavy**: This weapon is of the [Ultra Heavy class](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#ultra-heavy-weapons). Apply `double` the [Posture Loss](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#posture-loss) applied to the target if the weapon has the [Stagger](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#stagger) enchant. Gain Haste 2 post hit if you have Strength effect active.

**Repaired with:** Crimson Ingots

## Darkin Scythe
![darkin_scythe](https://user-images.githubusercontent.com/125290169/231573207-18f7d3a1-737a-44c6-ba00-9cde5c09b635.png)

Based on the weapon wielded by Kayn from League of Legends. `Damage: 9` `Attack speed: 1`
- **Inner Conflict**: Killing mobs harvests their souls, distinguishing between **Blue** and **Red** souls based on whether the mob was passive, wielding a ranged weapon, or whether the mob was a hostile monster. Each number of souls increases the damage of the weapon, to a max of `12`. When reaching max number of souls and bonus damage, the item transforms based on the dominant soul type. Enchants will carry over to the transforming weapon.
     - Dominant soul type **Red** turns into the [Darkin Scythe (prime)](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Weapons-&-Armor#darkin-scythe-prime)
     - Dominant soul type **Blue** turns into the [Shadow Assassin Scythe](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Weapons-&-Armor#shadow-assassin-scythe)

**Repaired with:** Verglas or Moonstone

## Darkin Scythe (prime)
![prime](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/c9dd35de-3c6c-4a75-911e-963c9366f2bb)

Based on the transformed weapon wielded by Rhaast from League of Legends. Can be made by transforming the [Darkin Scythe](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Weapons-&-Armor#darkin-scythe) with dominant soul type **Red** when it reaches max souls. `Damage: 12` `Attack speed: 1`
- **Omnivamp**: Heal `2 + ceil(x / 2) = 5 at max level` post hit, or `y * 0.25` from abilities if the item is not on cooldown, where `x = damage_enchant_level` and `y = ability_damage`, then set it on cooldown.
- **Umbral trespass**: Use while in combat with another entity to enter the last hurt mob's soul, becoming invisible and untargetable for `80 ticks (= 4 seconds)` before dismounting. On dismount, the target is dealt `20 + bonus_enchant_damage + x`, where `x = 10% off of targets max health`. **Omnivamp** will make you heal off of the damage.

**Repaired with:** Verglas or Moonstone

## Darkmoon Longbow
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/99d7f922-70e0-4fe7-9b4a-ae6fb9aad6d7)

Based on the legendary bow from Dark Souls 3 _(not to be confused with the light bow from DS1)_. Made with the [Essence of Eventide](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Items,-Blocks-&-Ores#essence-of-eventide--essence-of-luminescence). `Damage: 9` `Max Velocity: 3.15`
- **Heavy Haul**: Pull speed is increased by 5 ticks.
- **Moonlight Quiver**: Shoots moonlight arrows instead of normal arrows. They deal purely magic damage and will always pierce targets.
- **Arrow Storm**: Press ability keybind (LEFT_ALT by default) to shoot out an arrow storm cloud in a straight line that will rain down moonlight arrows. `Damage: 13 + power_enchant_level * 1.25`

**Repaired with:** Gold Ingots

## Dawnbreaker
![dawnbreaker_smith](https://user-images.githubusercontent.com/125290169/218559458-f11f0e5d-4d23-4b2f-bb58-9decf32c1804.png)

Based on the weapon from Skyrim. `Damage: 8` `Attack speed: 1.6`
- **Meridia's Retribution**: Killing _Undead_ has `x + 1 - 0.75^y` chance of causing an explosion where `x = config chance addition` and `y = amplifier value of the effect` [Retribution](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#retribution) that damages, applies [Fear](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#fear) and sets nearby _Undead_ on fire. `Damage: 10 + 5 * z` where `z = fire_aspect_enchant_level`.
- **Blazing Blade**: Empowered version of Fire Aspect. Set targets on fire post hit for `4 + 3 * x` seconds where `x = fire_aspect_enchant_level`.

**Repaired with:** Verglas or Moonstone

## Dragonslayer Swordspear
![dragonslayer_swordspear](https://user-images.githubusercontent.com/125290169/218559531-c82e2f5f-bf83-4788-a7b4-7dc27c207401.png)

Based on the weapon from Dark Souls III. Can be used like a trident to be thrown at mobs. `Damage: 8` `Attack speed: 1.4`
- **Lightning Call**: Use in off-hand to summon lightning on all non-tamable entities nearby if the skies are clear.
- **Storm Stomp**: If the skies weren't clear during **Lightning Call**, knock targets away instead. `Damage: 6` `Knockback: 5`
- **Infinity**: Item is not lost when thrown.
- **Divine Instrument**: When thrown at an entity, summon lightning on them if the skies are clear.
- **Weatherborn**: This weapons is empowered when it's raining. `Attack speed increase: 1.4 -> 1.8` `Attack damage increase: 8 -> 9`

**Repaired with:** Verglas or Moonstone

## Dragon Staff
![dragon_staff](https://user-images.githubusercontent.com/125290169/218559878-483ae10c-3939-406c-81a5-b01462ca70a8.png)

`Damage: 8` `Attack speed: 1.2`
- **Purified Mist**: Shoot a projectile that summons a purified dragon mist, affecting all targets inside with [Purified Mist](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#purified-mist), healing players and damaging other entities.
- **Vigorous Fog**: Using while crouching concentrates the mist, spraying out the mist, damaging and applying entities with [Purified Mist](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#purified-mist) effect. `Damage each tick: 2`

**Repaired with:** Verglas or Moonstone

## Draugr
![draugr](https://user-images.githubusercontent.com/125290169/218559999-962696fa-0348-4033-9b8f-539bfa9654b9.png)

Made with the [Essence of Eventide](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Items,-Blocks-&-Ores#essence-of-eventide--essence-of-luminescence). Is also dropped by killing the [Old Champion's Remains](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Bosses#the-old-champions-remains--the-frenzied-shade). `Attack speed: 1.6`
- **Night Stalker**: Have low damage during the day, but gain massive damage during the night. `Damage increase: 1 -> 11` 

**Repaired with:** Verglas or Moonstone

## Draupnir Spear
![draupnir_spear](https://user-images.githubusercontent.com/125290169/231582484-3eeb9430-05c9-4b2a-800b-cf3c4ca6a27f.png)

From the God of War series. Can be used like a trident to be thrown at mobs. `Damage: 8` `Attack speed: 1.4`
- **Infinity**: Item is not lost when thrown.
- **Draupnir's Wail**: Press ability keybind (LEFT_ALT by default) to strike the ground, dealing `10 + bonus_enchant_damage` damage to nearby enemies and detonating all previously thrown Draupnir Spears with explosion `power = 1 + sharpness_level / 2.5`. At `power > 2`, affect entities hit with Weakness `floor(power - 2)`.

**Repaired with:** Verglas or Moonstone

## Featherlight
![featherlight](https://user-images.githubusercontent.com/125290169/231571744-ff784e1b-238d-4c98-8d57-3640a921320a.png)

`Damage: 8` `Attack speed: 1.6`
- **Delicate Dragonglass**: Inscribed runes makes the heavy weapon light, resulting in naturally high attack speed with the benefits of an [ultra heavy weapon](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#ultra-heavy-weapons).
- **Ultra Heavy**: This weapon is of the [Ultra Heavy class](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#ultra-heavy-weapons). Apply `double` the [Posture Loss](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#posture-loss) applied to the target if the weapon has the [Stagger](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#stagger) enchant. Gain Haste 2 post hit if you have Strength effect active. Landing with [Calculated Fall](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#calculated-fall) while holding this weapon grants the additional ability to affect all entities hit with Slowness III and [Blight](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#blight) V.

**Repaired with:** Verglas or Moonstone

## Forlorn Scythe
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/451d3457-29b1-4d7e-9cf2-1507ffadde9c)

Based on the weapon from Dark Souls II. Can only be dropped by killing [Forlorn](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#forlorn). `Damage: 11` `Attack speed: 1`
- **Soul Trap**: Killing mobs harvests their soul. If you have summons nearby, press (V by default) to consume nearby summons to fill the weapon with their souls.
- **Corrupted Release**: Use to release a Wither Skull with your harvested souls, with every 3rd shot being a charged skull. Use early to detonate the previous projectile before it hits targets.

**Repaired with:** Lost Souls or Soul Ingots

## Freyr Sword
![freyr](https://user-images.githubusercontent.com/125290169/218560182-23c3ddc7-fc9c-4be6-af5c-497d5e725978.png)

Based on the legendary sword from Norse mythology. `Damage: 7` `Attack speed: 1.6`
- **Unburrowed Light**: Use to summon the **Sword of Freyr** to fight by your side. It will stay on your back and automatically attack nearby hostile creatures or mobs you target yourself, dealing the same damage as it would with enchants. Press keybind (R by default) or right click the sword to return it to your hand. Press keybind (Z by default) to switch between staying stationary in an area and follow you around. _Only one Freyr Sword may exist at a time. When you quit, the sword will stay on that position permanently until someone picks it up._

**Repaired with:** Verglas or Moonstone

## Frostmourne
![image](https://github.com/user-attachments/assets/459155aa-2009-4f01-9e3d-43a198d5afa6)

Can only be crafted in 1.1.4 or later. Can only be made with the soul of the [Night Prowler](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Bosses#night-prowler) and the soul of the [Day Stalker](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Bosses#day-stalker). `Damage: 11` `Attack speed: 1.6`
- **Frost Runes**: Apply [Permafrost](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#permafrost) post hit. `effect_level = ceil(damage_enchant_level)`
- **Icicle Explosion**: Entities that die with [Permafrost](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#permafrost) damage and spread it to nearby entities. `Damage: (effect_level + 1) * 1.5)`
- **Soul Trap**: Killing mobs harvests their soul. If you have summons nearby, press (V by default) to consume nearby summons to fill the weapon with their souls.
- **Soul Release**: With soul amount over 5, use to summon a familiar, randomly chosen between the [Frost Giant](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#frost-giant) and [Rime Spectre](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#rime-spectre).

**Repaired with:** Verglas or Moonstone

## Galeforce
![galeforce](https://user-images.githubusercontent.com/125290169/218560550-dc7f61c5-fa59-4802-8a49-3ac881e24d10.png)

Based on the bow from League of Legends. `Damage: 10` `Max Velocity: 3.15`
- **Cloudburst**:
    - Gain Speed after firing.
    - Press ability keybind (LEFT_ALT by default) to dash a direction, firing an arrow directly at the player's last attacked target. If there is no target, shoot straight forward instead. The damage of the arrow is boosted up to `100%` based on the `missing health` of the target hit.

**Repaired with:** Verglas or Moonstone

## Genesis Fracture
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/eeb34327-b7c1-4d1e-a445-32973b408e67)

Can only be made with the soul of the [Day Stalker](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Bosses#day-stalker). Is an upgraded version of the Dawnbreaker, and will therefore inherit it's abilities. `Damage: 10` `Attack speed: 1.2`
- **Meridia's Retribution**: Killing _Undead_ has `x + 1 - 0.75^y` chance of causing an explosion where `x = config chance addition` and `y = amplifier value of the effect` [Retribution](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#retribution) that damages, applies [Fear](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#fear) and sets nearby _Undead_ on fire. `Damage: 10 + 5 * z` where `z = fire_aspect_enchant_level`.
- **Blazing Blade**: Empowered version of Fire Aspect. Set targets on fire post hit for `4 + 3 * x` seconds where `x = fire_aspect_enchant_level`.
- **Chaos Storm**: Charge up and use the weapon to unleash a chaos storm, summoning randomly placed flame pillars around you that will explode after a short delay, knocking up and damaging targets hit. `Damage: 15 + damage_enchant_level * 2` `Knockup: 0.5` `Amount of flame pillars: 2 + 3 * damage_enchant_level`
- **Veil of Fire**: Press ability keybind (LEFT_ALT by default) to unleash **Meridia's Retribution** and apply [Veil of Fire](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#veil-of-fire) on yourself for `200 ticks`, or 10 seconds.

**Repaired with:** Verglas or Moonstone

## Guinsoo's Rageblade
![rageblade](https://user-images.githubusercontent.com/125290169/218561041-8ab18a4b-6ba0-4a44-91ee-f7ad4d163ff2.png)

Based on the item from League of Legends. `Damage: 7` `Attack speed: 1.6`
- **Fury**: Gain progressively more Haste post hit.
- **You're Mine**: Max Haste effect level is increased by the level of sweeping edge enchant. `max = 3 + sweeping_level`
- **My Only Chance**: Gain Strength 3 when on fire post hit.

**Repaired with:** Verglas or Moonstone

## Heap of Raw Iron (Guts' Sword)
![guts_sword](https://user-images.githubusercontent.com/125290169/218561151-a7e98d59-3412-4af7-9044-23c6495c3842.png)

Based on the legendary greatsword from Berserk. `Damage: 10` `Attack speed: 1`
- **Rage**: Press ability keybind (LEFT_ALT by default) to gain [Bloodthirsty](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#bloodthirsty) effect.
- **Ultra Heavy**: This weapon is of the [Ultra Heavy class](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#ultra-heavy-weapons). Apply `double` the [Posture Loss](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#posture-loss) applied to the target if the weapon has the [Stagger](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#stagger) enchant. Gain Haste 2 post hit if you have Strength effect active. Landing with [Calculated Fall](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#calculated-fall) while holding this weapon grants the additional ability to affect all entities hit with Wither II.

**Repaired with:** Iron Blocks

## Kraken Slayer
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/b55cf4db-de56-4fcc-a560-dd2fb588f039)

> A bow version of this item can be enabled in the config.

Based on the item from League of Legends. `Damage: (bow: 7, crossbow: 9) + quick_charge_level / 4` `Bow Max Velocity: 3.15` `Crossbow Velocity: 3`
- **Swift Draw**: Pull speed is increased by `10` ticks.
- **Bring it Down**: Every third shot will shoot an empowered bolt that will deal bonus `true` damage. `Bonus damage: 4`
> True damage is reduced by `60%` against players. Can be changed in config.
> Damage is also increased based on Quick Charge enchant level.

**Repaired with:** Gold Ingots

## Leviathan Axe
![leviathan_axe](https://user-images.githubusercontent.com/125290169/218561789-10e04901-e690-40b7-a944-f1b4133d51a1.png)

From the God of War series. Can be thrown like a trident at mobs. `Damage: 10` `Attack speed: 1.2`
- **Frost Runes**: Apply [Permafrost](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#permafrost) post hit. `effect_level = floor(bonus_enchant_damage)`
- **Icicle Explosion**: Entities that die with [Permafrost](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#permafrost) damage and spread it to nearby entities. `Damage: (effect_level + 1) * 1.5)`
- **Heavy Throw**: Throw the axe to [Permafrost](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#permafrost) mobs hit. `Damage: 7 + bonus_enchant_damage`
- **Soulbound**: Call back the weapon any time after thrown to return it to your hand. The weapon will still collide and apply it's effects on the way back. Default keybind to press is N.
- _Unstoppable Force: Throwing the axe at Mjölnir will cause a massive explosion._

**Repaired with:** Verglas or Moonstone

## Lich Bane
![lich_bane](https://user-images.githubusercontent.com/125290169/218562247-1bd3e986-4f38-4c5e-954a-605af8ff8472.png)

Based on the item from League of Legends. `Damage: 7` `Attack speed: 1.6`
- **Spellblade**: While the target has over `33%` health, deal bonus magic damage each hit. `bonus_damage = 2 + fire_aspect_enchant_level`
- **Blazing Blade**: Empowered version of Fire Aspect. Set targets on fire post hit for `4 + 3 * x` seconds where `x = fire_aspect_enchant_level`.

**Repaired with:** Verglas or Moonstone

## Master Sword
![master_sword](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/99099e97-6c5f-4ca4-9a54-b79fcdf12b01)

Based on the weapon wielded by Link from the Legend of Zelda franchise. Made in the smithing table. `Damage: 8` `Attack speed: 1.6`
- **Skyward Strikes**: While at full health, use to fire moonlight projectiles that deal `11 + (bonus_enchant_damage * (0.7 if bonus > 5, else 1))`. 
- **Righteous**: Does `2` increased damage against Undead.

**Repaired with:** Verglas or Moonstone

## Mjölnir
![mjolnir](https://user-images.githubusercontent.com/125290169/218562514-378cbbfb-28ba-4536-84a5-b4c9c070a387.png)

Based on the legendary hammer from Norse Mythology. Can be thrown like a trident at mobs. `Damage: 9` `Attack speed: 1.2`
- **Lightning Call**: Use while sneaking to smash the ground, damaging nearby mobs, while summoning lightning in a circle round that spreads out 3 times. `Damage: 8 + 2 * bonus_enchant_damage`
- **Divine Instrument**: When thrown at an entity, summon lightning on them if the skies are clear.
- **Soulbound**: Call back the weapon any time after thrown to return it to your hand. The weapon will still collide and apply it's effects on the way back. Default keybind to press is N.
- **Off-hand Flight**: Use in off-hand to Riptide into the skies. The flight distance is increased by `damage_enchant_level`.
- **Weatherborn**: This weapons is empowered when it's raining. `**Off-hand Flight** cooldown: 300 -> 0 (ticks)` `Attack damage: 9 -> 11`
- _Immovable Object: Throwing the hammer at the Leviathan Axe will cause a massive explosion._

**Repaired with:** Verglas or Moonstone

## Moonlight Greatsword
![moonlight_greatsword](https://user-images.githubusercontent.com/125290169/218562748-4a3a612e-5f9f-4264-b25d-79964432992c.png)

Based on the iconic weapon From Software made into their games. `Damage: 9` `Attack speed: 1.2`
- **Moonlight**: Use to shoot out moonlight projectiles. `Damage: 8 + (bonus_enchant_damage * (0.7 if bonus > 5, else 1))`

**Repaired with:** Verglas or Moonstone

## Moonlight Shortsword
![moonlight_shortsword](https://user-images.githubusercontent.com/125290169/218562761-27e36d42-ac8e-4704-9bfa-70cd4c530c7c.png)

Shortsword version of the Moonlight Greatsword. `Damage: 8` `Attack speed: 1.6`
- **Moonlight**:
    - Attack to summon small moonlight projectiles with low cooldown. `Damage: 3 + (bonus_enchant_damage * (0.7 if bonus > 5, else 1))`
    - Attacking with [Lunar Herald](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#lunar-herald) effect increases firerate of the projectiles massively.

**Repaired with:** Verglas or Moonstone

## Nightfall
![nightfall](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/8ee94b26-6478-47ff-ac63-0d1364739405)

Based on the weapon wielded by Mordekaiser from League of Legends. `Damage: 11` `Attack speed: 1`
- **Children of the Grave**: Killing undead may raise a [Remnant](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#remnant) companion.
- **Iron Stands Eternal**: Press ability keybind (LEFT_ALT by default) to gain Resistance 1 and Absorption 3.
- **Obliterate**: Use to charge and shatter the ground ahead of you, damaging and knocking up entities hit. `Damage: 18 + 2 * bonus_enchant_damage` `Knockup: 0.5`
- **Ultra Heavy**: This weapon is of the [Ultra Heavy class](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#ultra-heavy-weapons). Apply `double` the [Posture Loss](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#posture-loss) applied to the target if the weapon has the [Stagger](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#stagger) enchant. Gain Haste 2 post hit if you have Strength effect active. Landing with [Calculated Fall](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#calculated-fall) while holding this weapon grants the additional ability to have a chance to raise a [Remnant](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#remnant) companion for each undead killed.

**Repaired with:** Iron Blocks

## Night's Edge
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/3b1dcb24-a28d-432a-822d-d309729b4ba6)

Can only be made with the soul of the [Night Prowler](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Bosses#night-prowler). `Damage: 10` `Attack speed: 1.2`
- **Edge of Night**:
    - Charge up and use to summon a line of Edges of Night, giant swords that act like evoker fangs. `Damage: 10 + 2 * damage_enchant_level`
    - Press ability keybind (LEFT_ALT by default) to summon a circle of Edges of Night instead, rippling outwards from the center `3 + floor(damage_enchant_level / 2)` times.
- **Blight**: Apply [Blight](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#blight) on the target post hit, with amplifier/effect level on the target increasing by `1` for each hit. At effect level over `10`, the target is affected by [Decay](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#decay) too. [Blight](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#blight) increases the damage the target takes in percentage based on the target's armor amount.

**Repaired with:** Verglas or Moonstone

## Pure Moonlight Greatsword
![pure_greatsword](https://user-images.githubusercontent.com/125290169/218563326-f149f09b-c07a-456c-862d-40905a440f31.png)

Can be crafted with any Moonlight Sword and the [Essence of Luminescence](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Items,-Blocks-&-Ores#essence-of-eventide--essence-of-luminescence). `Damage: 11` `Attack speed: 1.2`
- **Moonlight**: Use to summon 3 split moonlight projectiles. `Damage: 9 + (bonus_enchant_damage * (0.7 if bonus > 5, else 1))`

**Repaired with:** Verglas or Moonstone

## Shadow Assassin Scythe
![scythe](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/6e2e17ff-a347-4947-87bc-f36abf6ab84a)

Based on the transformed weapon wielded by shadow assassin Kayn from League of Legends. Can be made by transforming the [Darkin Scythe](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Weapons-&-Armor#darkin-scythe) with dominant soul type **Blue** when it reaches max souls. `Damage: 12` `Attack speed: 1`
- **Shadow Step**: For the first `3 seconds` in combat, gain `2 attack damage` and Speed with amplifier `floor(damage_enchant_level / 2)` (amplifier 0 means Speed 1) post hit.
- **Umbral trespass**: Use while in combat with another entity to enter the last hurt mob's soul, becoming invisible and untargetable for `120 ticks (= 6 seconds)` before dismounting. On dismount, the target is dealt `40 + bonus_enchant_damage`.

**Repaired with:** Verglas or Moonstone

## Skofnung
![skofnung](https://user-images.githubusercontent.com/125290169/218563396-c8e2d6c0-26d8-4341-b445-e2833c6a2ceb.png)

Based on the legendary blade from Norse mythology. `Damage: 8` `Attack speed: 1.6`
- **Thousand Cuts**: Mobs hit will be affected with the [Cursed Wounds](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#cursed-wounds), disabling all healing on the target for `100 + damage_enchant_level * 40` ticks.
- **Supernatural Sharpness**: Use the [Skofnung Stone](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Items,-Blocks-&-Ores#skofnung-stone) while Skofnung is in hand to empower it for the next `8 hits`. While empowered, the sword also applies [Bleed](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#bleed) post hit for `80 ticks (4 seconds)`. `Damage increase: 8 -> 10`

**Repaired with:** Verglas or Moonstone

## Soul Reaper
![soul_reaper](https://user-images.githubusercontent.com/125290169/218563651-a9c0b2f8-1925-4357-b159-d60ec10b8609.png)

`Damage: 11` `Attack speed: 1`
- **Soul Trap**: Killing mobs harvests their soul. If you have summons nearby, press (V by default) to consume nearby summons to fill the weapon with their souls.
- **Soul Release**: Use to summon a familiar with the strength based on the amount of harvested souls.
    - 3 or less souls: Summon [Familiar Ghost](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#familiar-ghost).
    - 10 or less (or when sneaking): Summon a [Forlorn](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#forlorn) companion.
    - 30 or above: Summon the [Soulmass](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#soulmass).

**Repaired with:** Verglas or Moonstone

## Sting
![sting](https://user-images.githubusercontent.com/125290169/231569265-ae332cb6-92f5-41de-b49f-b50e7ca73224.png)

Based on the sword from the Tolkien universe. `Damage: 6` `Attack speed: 1.6`
- **Luminescence**: Lights up when hostiles are around.
- **Spider's Bane**: Deal increased damage against Arthropods (spiders, silverfish etc.). `Damage increase: 6 -> 10 (4)`

**Repaired with:** Verglas or Moonstone

## Translucent weapons
![glaive](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/ac8cb20a-0be6-4699-bcf0-025666aa9cc2)

`Damage: 7` `Attack speed: 1.4`

![greatsword](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/5b61ef98-dfd0-4c7b-84d8-02dc987962f9)

`Damage: 8` `Attack speed: 1.2`

![sword](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/70d0fd7f-3f7f-4a0b-a400-48771b56ceb6)

`Damage: 6` `Attack speed: 1.6`

Wielded by the [Remnants](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#remnant).

**Repaired with:** Lost Souls or Soul Ingots

## Whirligig Sawblade
![sawblade](https://user-images.githubusercontent.com/125290169/218563805-7ccf0e73-84d5-4c17-a1bd-739f807b0006.png)

Based on the weapon from Bloodborne. `Damage: 8` `Attack speed: 1.6`
- **Rip and Tear**: Use to decimate mobs ahead, applying [Bleed](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#bleed) and dealing `5 + bonus_enchant_damage` each tick.

**Repaired with:** Iron Blocks

## Withered Wabbajack
![wabbajack](https://user-images.githubusercontent.com/125290169/218563871-b40cf086-95ed-4c57-9177-c918c42991d0.png)

Based on the Wabbajack from Skyrim. `Damage: 8` `Attack speed: 1.2`

**Repaired with:** Verglas or Moonstone

Use to fire random projectiles, occasionally shooting a wabbajack wither skull that has it's own unique effects. The variable `luck_factor = luck_effect_level * 2 + 2` (will turn negative when having Unluck effect) increases the chance for **Beneficial** rolls, reduces chance for **Bad** ones and does nothing to **Neutral** ones. Each value of `luck_factor` represents an increase/decrease in percentage (example: Luck effect level 2 -> `luck_factor = 4 (= 40%)`. 

Random projectile list ranging from Beneficial, Neutral and Bad, with some using the variable `power = random between 0 and 6 + luck_factor`:
- **Beneficial**: The custom Withered Wabbajack projectile
- **Neutral**: 
    - Purified Mist projectile (used by the Dragon Staff) with `radius = 2 + (random between 0 and 1) * luck_factor`
    - Ghast Fireballs with random `power`
    - Growing Fireball that grows over `duration = random between 10 and (100 + 20 * luck_factor) ticks` with `radius_growth = (1 + random_float * 10 * luck_factor) / duration` with projectile `speed = (random between 25 and (300 + 20 * luck_factor)) / 100`
- **Bad**: Arrows, Eggs, Ender Pearls, Experience Bottles, Small (Blaze) Fireballs, Snowballs, Wither Skull

List of effects the custom Withered Wabbajack projectile can do:

On any collision with variable `power = (random between 0 and (10 + luck_factor)) + luck_factor`:
- **Beneficial**:
    - Summon `power` amounts of lightning
    - Explode with random `power`
- **Neutral**: None.
- **Bad**:
    - Summon `power` amounts of random entities
        - **Beneficial**: Expirience orbs
        - **Neutral**: Cow, Cod, Salmon, Tropical Fish, Wandering Trader, Chicken, Sheep
        - **Bad**: Creeper, Zombie, Endermite, Bee, Pufferfish, Vex, Skeleton, Drowned, Guardian
    - Summon `power` amounts of a specific random entity (same list as above)
    - Summon `power * 2` amounts of Bats
    - Apply Darkness effect on the user for 3 seconds
    - Summon random particles
- _Really Bad: 1% to summon 3 Wardens or 3 Withers_

On entity hit:
- 40% chance to deal `power = (random between 0 and (75 + luck_factor * 5)) + luck_factor * 5` amounts of magic damage
- 10% chance to remove the armor of the target hit or the user's with the `chance = (random between 0 and (20 + luck_factor)) + luck_factor`, with `chance > 10` removing the targets, while `chance < 10` removes user's
- 30% chance to add effect to target
- 20% chance to add effect to user

Effects include every single effect in the game, including from other mods. Their reduced/increased chances are based on whether they are beneficial, neutral or bad. The effect level is equal to `amplifier = (random between 0 and (3 + luck_factor)) + luck_factor / 2` and the duration is equal to `duration = (random between 0 and (300 + luck_factor * 50)) + luck_factor * 50 (ticks)`.

# Gun items
Items based on the weapons from Bloodborne. Shoots silver bullets that has increased damage against undead mobs. They also apply posture loss at a `75 %` effectiveness against players.

## Blunderbuss
![blunderbuss](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/6ed10d24-06a0-4df2-8569-36e361c43b46)

A heavy shotgun that uses Silver Bullets to shoot a blast of projectiles, with each bullet applying effects.

`Damage: 13`
`Posture loss: 25`
`Cooldown in ticks: 80`
`Bullets needed: 2`

## Hunter Cannon
![cannon](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/6d06de2a-4098-4613-8767-f490ce3ae1bc)

A powerful weapon that uses 10 Silver Bullets to shoot a giant cannon ball at it's targets. It deals heavy damage, at the cost of high cooldown time.

`Damage: 30`
`Posture loss: 60`
`Cooldown in ticks: 300`
`Bullets needed: 10`

## Hunter Pistol
![pistol](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/be881508-249c-4c12-b72d-3629bbd73ba7)

One of the simpler guns from the Bloodborne series. It uses Silver Bullets to shoot one bullet at a time with low reload speed.

`Damage: 6`
`Posture loss: 30`
`Cooldown in ticks: 50`
`Bullets needed: 1`

## Gatling Gun
![gatling](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/e48bbc68-30e2-4227-82fc-467a147b5a35)

Hold to fire a barrages for a set time based on the [Quick Reload](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#quick-reloadfast-hands) enchant, then goes on cooldown.

`Damage: 3`
`Posture loss: 9`
`Cooldown in ticks: 120`
`Max use time in ticks: 100`
`Bullets needed: 1`

# Trick-weapons
Based on the unique weapons from Bloodborne, trickweapons are weapons that can transform into other types of weapons with the press of a keybind (default is B).
## Kirkhammer
![kirkhammer](https://user-images.githubusercontent.com/125290169/231579122-705d236a-165a-44ac-b886-224a42c8e5d1.png)

Kirkhammer is a heavy blunt weapon that can switch into the swift and light Silver Sword. `Damage: 9` `Attack speed: 1`
- **Ultra Heavy**: This weapon is of the [Ultra Heavy class](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#ultra-heavy-weapons). Apply `double` the [Posture Loss](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mechanics#posture-loss) applied to the target if the weapon has the [Stagger](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#stagger) enchant. Gain Haste 2 post hit if you have Strength effect active.

**Repaired with:** Iron Blocks

## Silver Sword
The Silver Sword cannot be crafted, rather only switched to by other trickweapons. `Damage: 6` `Attack speed: 1.6`
- **Righteous**: Does increased damage against undead (zombies, skeletons, etc). `Bonus damage: 2 + fire_aspect_level`

**Repaired with:** Iron Blocks

## Ludwig's Holy Blade
![holy_greatsword](https://user-images.githubusercontent.com/125290169/231580635-0fd16a79-f28d-42ed-a593-f7eb1ca2691c.png)

Ludwig's Holy Blade is a greatsword that can be switched into the Silver Sword. `Damage: 8` `Attack speed: 1.2`
- **Righteous**: Does increased damage against undead (zombies, skeletons, etc). `Bonus damage: 2 + fire_aspect_level`

**Repaired with:** Iron Blocks

## Holy Moonlight Sword
![holy_moonlight_sword](https://user-images.githubusercontent.com/125290169/231580810-8aa39f3e-6f24-46d2-aa29-cf43a7d28ae5.png)

The Holy Moonlight Sword is a trickweapon that can transform into the Holy Moonlight Greatsword. It's main purpose is to grant more charge than the greatsword can for the greatsword's special ability. `Damage: 8` `Attack speed: 1.6`
- **Righteous**: Does increased damage against undead (zombies, skeletons, etc). `Bonus damage: 2 + fire_aspect_level`
- **Charging**: Each hit will add **charge** to the sword, at a max charge of 50. `amount = 3 + damage_enchant_level`

**Repaired with:** Verglas or Moonstone

## Holy Moonlight Greatsword
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/adb77e04-41b8-435d-adaf-b2bda2d37a0f)

> Image shows non-charged and fully charged Holy Moonlight Swords and Greatswords

Can only be aquired by transforming the the Holy Moonlight Sword. `Damage: 10` `Attack speed: 1.2`
- **Righteous**: Does increased damage against undead (zombies, skeletons, etc). `Bonus damage: 2 + fire_aspect_level`
- **Charging**: Each hit will add **charge** to the sword, at a max charge of 50. `amount = 1 + damage_enchant_level`
- **Potential**: This weapon needs **charge** to use it's special ability. Upon use of it, the **charge** will be consumed.
- **Moonfall**: Use to obliterate the ground ahead of you, causing `5 + damage_enchant_level` ruptures down the aimed path, knocking up and damaging all mobs hit. `Damage: 20 + 2 * bonus_enchant_damage` `Knockup: 0.3 + damage_enchant_level / 10`

**Repaired with:** Verglas or Moonstone

# Armor
## Arkenplate
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/657f68c8-bd9b-450e-99be-43c2ee2bb9a6)

- **Unbreakable**: When under 50% health, gain infinite Resistance II.
- **Aftershock**: Upon taking damage while under 50% health, cause an explosion that knocks away enemies around you with strength based on Unbreaking level.

## Chaos Crown
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/d6255251-05b9-4d5e-8b35-2082aff76af5)

Dropped by the Monarch of Chaos.
- **Emperor**: Equip to gain immunity to Decay, Regeneration while having Decay and permanent Luck.
- **Hex of Reversal**: Flip any harmful status effect you have to a positive counterpart with a third of the duration and half the amplifier while not on cooldown. Default effect is Regeneration if no counterpart is found.

## Chaos Helmet
![chaos_helm](https://user-images.githubusercontent.com/125290169/218564948-1f8b5b5f-3696-43e8-af9e-8335dc0f0cf0.png)

The Chaos Helmet grants the same effects that Chaos Crown does, without the cost of having low defense.

## Cape of Chaos
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/ac367b5a-e359-4899-8b1c-a99292df80c1)

Dropped by the Monarch of Chaos. When worn, will turn all surrounding grass and other vegetation into Withered counterparts that will inflict all mobs with [Decay](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#decay) status effect. Having the cape on naturally grants immunity to the de-buff's effect. Flowers will be turned into [Hydrangea](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Items,-Blocks-&-Ores#hydrangea--oleander) and large flowers will turn into [Oleander](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Items,-Blocks-&-Ores#hydrangea--oleander).

## Hallowheart
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/695aadcc-8b90-4174-8954-17ae66cac30c)

- **Unceasing**:
    - Under 50% health, gain immunity to Wither.
    - Use ability keybind (LEFT_ALT by default) to gain Life Leach effect. Heal continuously if your current target has a damage over time effect, such as Wither, Poison, etc.
- **Infectious**: Upon taking damage while having Life Leach effect, apply Wither to the attacker.

## Infused Arkenplate
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/d0a41d59-6dc1-492d-a4d4-40c84d14b3c4)

Can only be made with the soul of the Night Prowler.
- **Unbreakable**: When under 50% health, gain infinite Resistance II.
- **Aftershock**: Upon taking damage while under 50% health, cause an explosion that knocks away enemies around you with strength based on Unbreaking level. When infused, also apply Weakness II to all targets hit.
- **Mirror**: When your health is less than 33%, bounce off all incoming projectiles.

## Infused Hallowheart
![image](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/f5f05248-96df-47f6-9f4a-5a5d74b79409)

Can only be made with the soul of the Day Stalker.
- **Unceasing**:
    - Under 50% health, gain immunity to Wither.
    - Use ability keybind (LEFT_ALT by default) to gain Life Leach effect. Heal continuously if your current target has a damage over time effect, such as Wither, Poison, etc.
- **Infectious**: Upon taking damage while having Life Leach effect, apply Wither to the attacker. While enhanced, also set the target on fire.
- **Unburnable**: Gain permanent Fire Resistance.
- **Exalt**: Gain Regeneration while on fire. Also gain Strength with amplifier level based on missing health (1 when < 50%, 2 when < 25%).

## Forlorn Armor set

![head](https://github.com/user-attachments/assets/7c9a7f91-fe7e-461d-a0fc-52074b35e826)
![chest](https://github.com/user-attachments/assets/7680cb9a-8bfc-4469-9519-26b872588057)
![legs](https://github.com/user-attachments/assets/faaf810c-1241-4820-b216-1efa3e407187)
![boots](https://github.com/user-attachments/assets/c03a0443-1f68-47cf-926e-3b51a0d49ab1)

Also dropped by [Forlorn](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Mobs#forlorn). Grants the same resistance as Diamond armor. While wearing a full set, nearby dying entities will heal the user.

## Soul Robes Armor set
![head](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/52f62e99-6c70-4636-ba39-7c59ba2a0df1)
![chest](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/2a56dcf8-fdf3-44af-8eb7-3c219af3e5cd)
![pants](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/6116a59a-648e-4954-8381-11bd5590ed74)
![feet](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/3e3b0a18-bd1b-4def-b8a6-6820cf4f18a1)

> Armor points for boots to the left, helmet to right: {2, 3, 4, 3}

Is worn by Dark Sorcerers. Having the full armor set equipped grants permanent [Magic Resistance 2](https://github.com/mariumbacchus/Soulslike-Weaponry/wiki/Enchants-&-Effects#magic-resistance) and Night Vision.

## Soul Ingot Armor set
![head](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/49262119-56aa-4d33-99b1-66dbdd65ae4e)
![chest](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/766ad588-3503-409a-88e5-25add4adf8d6)
![leg](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/04e4b111-eb5d-4c46-8c0f-7e296068bdb5)
![boots](https://github.com/mariumbacchus/Soulslike-Weaponry/assets/125290169/47970ce3-16cd-4358-a190-78f79ea6b665)

> Armor points for boots to the left, helmet to right: {3, 5, 7, 3}

Worn by Remnants. Can be crafted with Soul Ingots. Grants more resistance than iron armor, but still less than diamond. Wearing a full set grants permanent Resistance 1.
