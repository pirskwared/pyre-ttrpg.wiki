# Initiative

When combat starts, all creatures roll d20 + Perception, and the result becomes their Initiative for the combat.

If a creature wakes up during combat, its initiative starts at 0.

Initiative represents combat awareness.

In each 6 second combat round, each creature gets 1 turn.

To determine the first turn, the creature with highest initative goes first.

The creature gets 6 action points to spend actions on.

Once they pass their turn, unspent action points are added to their initiative, if they are conscious.

At the end of each turn, the next turn is given to the creature with the highest initiative that hasn't had a turn yet.

Once all creatures have taken a turn, the round is over and a new round begins.

At the end of each round, check the duration on each temporary effect. Remove one duration counter from each effect.

# Actions

## Attack

Attacking consumes action points based on the weapon's size.

| Weapon Size | AP | Size 5 | Size 6 | Size 7 | Size 8 | Size 9 | Size 10 | Size 11 | Size 12 | Size 13 |
|-|-|-|-|-|-|-|-|-|-|-|
| Equal to your Size value + 2 | 6 AP | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| Equal to your Size value + 1 | 4 AP | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
| Equal to your Size value | 4 AP | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| Less than your Size value | 3 AP | 4 | 5 | 6 | 7 | 8 | 9 or less | 10 or less | 11 or less | 12 or less |
| Less than x3/4 your Size value | 2 AP | 3 | 4 | 5 or less | 6 or less | 7 or less | 7 or less | 8 or less | 9 or less | 10 or less |
| Less than x1/2 your Size value | 1 AP | 2 or less | 3 or less | 3 or less | 4 or less | 4 or less | 5 or less | 5 or less | 6 or less | 6 or less |

Additional attacks with the same weapon cost 1 AP per swing, and each one takes a -5 penalty for each attack made this turn.

- Attacker rolls their attack value: d20 + DEX + STR + Combat Skill + Weapon Skill
  - If the attack is at range, subtract 1 for every 10 feet of range
- Defender may either:
  - Use no defense, making their defense value equal to 10 - SIZ
  - Use active defense, spending 1 Initiative to roll d20 - SIZ + DEX
- If the attack value equals or beats the defense value, the attack hits
- If any of the attacking weapon's damage dice have a precision value, the attacker may reroll against the same defense value. If this hits, the attacker may add one additional die of that type, and may continue to try again to a maximum number of attempts equal to the precision value.
- The defender takes force damage equal to the STR of the weapon, plus results of damage dice (and type) for the weapon.
- The defender subtracts damage blocked by armor, and the armor takes that damage.
- If the weapon had a strength penalty instead of a bonus, the weapon still does damage normally, but the wielder reduces the overall damage they take by the penalty amount, to a minimum of 1. Weapons, shields, or armor used to block that damage also reduces the amount of overall damage they take, to a minimum of 0.

## Step

1 AP to move one square, without provoking attacks of opportunity.

## Move

2 AP to move your speed, 1 AP to run up to your speed in a straight, unobstructed line. Movement penalties apply.

#### Jumping during movement

During movement, you may spend 1 AP to jump. You gain +1 for each Run spent moving in the same direction as the jump before leaping.

When you Jump, you roll d20 + STR + Acrobatics. The value of the roll is then spent as follows:

| Movement | Cost |
|-|-|
| 1 ft lateral | 2 |
| 1 ft vertical (up) | 4 |

For every 5 ft you fall, you may move an additional 5 ft laterally.

If you fail, you may attempt to catch yourself on an object that you could reach by jumping. Make a climbing check against 10 + how many points you would need to have jumped to the object. If you succeed, you catch yourself, otherwise you fall.

You take 1d6 force damage per 5 feet fallen. When you fall, you must make a d20 Jump roll vs the number of feet fallen or fall prone when you land.

You gain advantage if you have a touchable wall to brace against throughout the jump, or if you are vaulting over a touchable object.

Feats:

- Aim: For 1 AP, you may roll perception against your range penalty: If you win, the penalty applies at half.
- Power Attack: Add STR to attack rolls if the weapon uses your STR for damage.
- Dodge: Add your Acrobatics to active defense rolls
- Parry: Add your weapon skill to active defense rolls, if you have a weapon free to attack with. If the attack fails by the same amount as you added for the Parry, you take the force damage from the attack, and the weapons deal damage to each other. If the weapon breaks, the attack now counts as a hit, and the attacker may reroll for precision damage against the same defense value. You take less overall damage equal to what your parrying weapon took.
- Riposte: If you sucessfully use parry and take no damage, the creature that attacked you provokes an attack of opportunity from you, which you may use if you have Combat Reflexes.
- Block: Add your shield skill to active defense rolls, if you have a shield free to block with. If the attack fails by the same amount as you added for the Block, you take the force damage from the attack, and the weapon deals damage to the shield. If the shield is destroyed, the attack now counts as a hit, and the attacker may reroll for precision damage against the same defense value. You take less overall damage equal to what the shield took.
- Combat Reflexes: While opponents are within your reach, and you have a weapon free to attack with, opponents who move past you or perform non combat actions may provoke attacks of opportunity from you (GM discretion). You may spend initiative as though it were AP to make a single attack against them as they move by or are distracted. They may defend as normal.

# Damage

Each creature has an energy stat, derived from their maximum Constitution value plus their maximum Size value.

An energy point represents a full night's sleep worth of energy.

When you take lethal damage, you have the option of taking damage in the form of energy damage if you are conscious. If you choose not to, or can't you take damage to one of your physical attributes (your choice between STR, DEX, and CON, unless the GM says otherwise).

When creatures takes energy damage, they mark it on their sheet. Once you have taken as much energy damage as your energy stat, you are exhausted, and all further energy damage becomes physical attribute damage.

When you take attribute damage, you take a -1 to your effective modifier and value until the damage is healed. Derived stats, like Speed and Energy, don't change.

Once your effective value drops to zero, the following happens:

| Attribute | Effect |
|-|-|
| 0 Str | Paralyzed |
| 0 Dex | Paralyzed |
| 0 Con | Death |
| 0 Int | Braindead |
| 0 Wis | Coma |
| 0 Cha | Insanity |

Thus, generally assign as much damage to STR and DEX as possible before assigning to CON.

In addition to Energy and Attributes, damage can be applied to stats like Speed.

# Drain

Drain is the same as damage, however it does not heal naturally. Drain can also be applied to stats like Energy or Speed.

# Shock

Massive damage can incur shock.

A shock roll is a d20 + CON + Will that you make against the total damage you have taken when you take it. If you succeed, you are not affected, but if you fail, you are Stunned by how much you fail by.

If your energy is at 0 when you make a shock roll, you fall unconscious if you fail.

# Stun

If you are stunned, you cannot take reactions. On your next turn, you immediately reduce your AP by the stun amount, to a max of 5, and reduce the stun by the same amount. For example, stun 4 would take 4 AP from your next turn, but Stun 7 would take 5 from your next turn and 2 from you next turn after that.

# Recovery

A creature can recover given a full rest (6 hours, or twelve 90 minute sleep cycles for a Human), or recovers half if that rest is interrupted. It recovers all temporary Attribute and temporary Energy damage, and 1 + CON (minimum 1) Energy.

If the creature's energy is full, or becomes full, it also heals 1 point of Attribute damage.

Non living creaturs follow their own recovery rules.