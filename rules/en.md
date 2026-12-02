# Lockpicking by complexity

Rules to pick a lock in the fifth edition, playable on paper too: adapted by Stefano Caronia from [Bob World Builder's lockpicking minigame](https://www.youtube.com/watch?v=mUFjX2Hhw4A). The extension `@rpgengine/lockpicking` rolls the dice and keeps the attempt.

## Complexity and lockpicking rolls

Instead of rolling a d20 against the DC, you roll several d6. A trap stays a d20 check. The number of d6 is read on this table:

| Lock DC | Tools required | Complexity / rounds | d6, proficient | d6, not proficient | Time, proficient |
| :---: | :---: | :---: | :---: | :---: | ---: |
| 5 | | 1 | 2 - Dex | 4 | 6 s |
| 10 | | 2 | 4 - Dex | 8 | 12 s |
| 15 | Yes | 3 | 6 - Dex | 12 | 18 s |
| 20 | Yes | 4 | 8 - Dex | 16 | 24 s |
| 25 | Yes | 5 | 10 - Dex | 20 | 30 s |
| 30 | Yes | 6 | 12 - Dex | 24 | 36 s |

- **Lock DC** = the lock's DC rounded to the nearest 5 (13 becomes 15, 12 becomes 10). The DC belongs to the lock, set by how it is made, never by who picks it.
- **Complexity** = Lock DC / 5.
- **d6 to roll** = Complexity × 2 − Dexterity\*.

\*Only a rogue may take dice away with their Dexterity modifier, as picking locks is their trade; never more than 2, and a negative modifier adds none. With no dice left, the lock opens with an action, without a roll.

**Complexity** says how many d6 to roll to open the lock, and how many rounds it takes. In **rounds** (in a fight) you roll **2d6** a round; outside rounds you may roll them all in a row or at once, taking the time required: 6 seconds for each 2 dice.
A **1** is a **failure**: the lock resets and you start over.

## Failures

Failures in a row carry consequences:

- **First failure**: the lock *resets, and you start over*.
- **Second failure**: the lock resets and shows *signs of tampering*.
- **Third failure**: the lock resets and *its complexity rises by 1* (it is getting ruined); tools stay required by its starting DC.
- **Fourth failure**: the lock *jams* and cannot be picked anymore. If a Dexterity check fails to meet the lock's original DC, *the thieves' tools break too*.

The game master may rule that the lock breaks sooner, never jams, or anything else that makes sense in play.
Rolling all the dice at once, several 1s count as one failure.

## Without proficiency

Without proficiency in **thieves' tools**, you may try only with a tool: thieves' tools, a screwdriver, a knife, never bare hands. Roll **Complexity × 4** d6, with no rerolls, taking twice the time.
The lock **jams at the first failure** (at the second at DC 5).

## Proficiency and rerolls

With proficiency in **thieves' tools**, you have as many **rerolls** as your proficiency bonus, regained after a short rest.
An attempt may use **at most 1** (**2** with expertise in thieves' tools).
If, rolling all the dice at once, more than one 1 comes up, you need as many rerolls as there are 1s to avert the failure; if they are not enough, none is spent and it is a failure.

---

Lockpicking by complexity, adapted by Stefano Caronia from Bob World Builder's lockpicking minigame, is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0): you may copy, adapt and share it, commercially too, crediting "Lockpicking by complexity, adapted by Stefano Caronia from Bob World Builder's lockpicking minigame, CC BY 4.0" and saying what you changed. Compatible with fifth edition.
