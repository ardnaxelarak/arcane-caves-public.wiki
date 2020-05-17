## Learning Spells from Books
There are a number of factors that contribute to whether you will be able to successfully learn a spell from a spellbook on any given try. These include:
- your character level
- your TAL score
- your [proficiency](Skills) with the spell's school
- the level of the spell

To calculate if an attempt is successful, a sample is taken from a normal distribution with a standard deviation of 10 is used, with the mean calculated as follows:

`μ = (character level) + 3 * TAL + proficiency(spell school)`

The result is then compared to the spell's level. If the result is greater than the level, you succeed and learn the spell. If the result is less, you fail. It is planned to add negative effects associated with failing, where the greater the amount by which you fail correlates with worse effects, but that has not yet been implemented.

Success will give you the level of the spell successful credits toward increasing your skill in that category; failure will give one failure credit.

Reading a spellbook (regardless of success or failure) takes `2 * (spell level) * (move energy)` energy.

## Casting Spells
Casting a spell uses essentially the same calculation as learning a spell from a spellbook, with the TAL component replaced with AFF. Thus, the mean of the normal distribution is

`μ = (character level) + 3 * AFF + proficiency(spell school)`

and the standard deviation is 10. The result is again compared to the spell level, and a greater result means a success and a lower result is failure.

Casting a spell requires an amount of mana equal to five times the spell's level. Failed attempt cost half as much mana.

## Spell Effects
### Cure Light Wounds (Healing 1)
- Heals the caster *x* hp, where *x* is a normal random variable with standard deviation 10 and mean `50 + 5 * ARC + 5 * proficiency(healing)`, but always at least 10 hp.