## Skill Groups
At present there are 14 different skill groups, divided into Brawling (fighting with no weapon), seven melee weapon groups, three ranged weapon groups, and three spell groups.
- Brawling
- Axes
- Bludgeons
- Heavy Blades
- Light Blades
- Polearms
- Spears
- Staves
- Bows
- Darts
- Slings
- Attack Spells
- Divination Spells
- Healing Spells

## Proficiency modifiers
For the weapon skills and brawling, there is a bonus or penalty to both accuracy and damage when attacking with a weapon from that group. The modifier is equal to ![f1], where *x* is the proficiency level with that skill group.

Thus,
- at level 0, there is a penalty of -4.39
- at level 1, there is no modifier
- at level 2, there is a bonus of 2.04
- at level 3, there is a bonus of 3.39
- at level 4, there is a bonus of 4.39

and so on, with the bonus increasing by a lesser amount with each level. There is currently no maximum level.

For spells, the modifiers are half those of that for weapons, and apply to both the success rate of learning spells from spellbooks and the success rate of casting spells. Thus the equation is ![f2], and the first few level modifiers are:
- at level 0, there is a penalty of -2.20
- at level 1, there is no modifier
- at level 2, there is a bonus of 1.02
- at level 3, there is a bonus of 1.70
- at level 4, there is a bonus of 2.20

and so on.

## Improving Skills

In order to gain levels in skill proficiencies, you must both succeed and fail at using the skill.

For weapon skills, failure is defined as either missing an opponent with an attack with a weapon from that group, or hitting but dealing no damage due to armor. Success is successfully hitting an opponent and dealing damage. To get to the next level in a weapon skill, you must hit successfully 5 * 5*x* times, where *x* is your current skill level, and miss 10 times. These can happen in any order, but then one final hit is necessary to progress to the next level. Thus, you will never gain a skill level on a miss.

For spell skills, failure is defined as failure to learn a spell from a spellbook or failure to cast a spell. Success is successfully learning a spell or casting a spell. To get to the next level in a spell skill, you must succeed 3 + 6*x* times, where *x* is your current skill level, and fail 3 times. Like with weapon skills, this can happen in any order, but then a final success is needed to accomplish the increase in level. For spell skills, each success counts as a number of successes equal to the spell's level, but each failure always counts as only one failure.

[f1]: http://mathurl.com/render.cgi?%5Cinlinemode%204*%5Cln%5Cleft%28%5Cfrac%7B2x+1%7D%7B3%7D%5Cright%29%5Cnocache
[f2]: http://mathurl.com/render.cgi?%5Cinlinemode%202*%5Cln%5Cleft%28%5Cfrac%7B2x+1%7D%7B3%7D%5Cright%29%5Cnocache