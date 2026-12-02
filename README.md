# Lockpicking by complexity

An extension for [RPG Engine](https://github.com/stefanocaronia/rpg-engine), compatible with fifth edition: in place of the d20 check with thieves' tools, a lock is opened with d6 by its complexity, from its DC rounded to 5. A 1 resets the lock; failures in a row leave signs of tampering, make it harder, then jam it. A rogue takes dice away with their Dexterity; proficiency with thieves' tools gives rerolls, as many as the proficiency bonus, back with a short rest, one an attempt at most, two with expertise. Who is not proficient may still try with a tool of their inventory, such as a knife: four dice a step, no rerolls, and the lock jams at the first failure, at DC 5 the second. In a fight two dice a round, outside one all at once. The engine rolls, asks the player for their rolls and keeps the attempt; the master tells the pins giving way. On the dashboard, the attempt of the party is a card beside the rolls, never the lock's name nor its DC.

The rules, to play them on paper too: [in English](rules/en.md), [in Italian](rules/it.md).

This package works only inside [RPG Engine](https://github.com/stefanocaronia/rpg-engine): it is an extension the engine installs into a campaign, not a library of its own.

## Install

From a campaign, with RPG Engine 0.6.0 or later: `rpg package install lockpicking`, or ask the master to install it. It needs a campaign of the fifth edition, the `5e` system (`@rpgengine/system-5e`), and each lock its DC on its page first: `rpg write "Crypt door" --set lock-dc=15`.

## On the dashboard

Its code in the dashboard's page, `src/page.tsx` built to `dist/page.js`, draws the cylinder of the card and the widget from the data its hook gives (`src/tumblers.ts`): a chamber for each die with its spring and pins, a pin passed caught over the shear line, one held half way, a 1 marked, and a pick of a fixed length that slides under the pin it works on, out of the lock once it opens. Its pins rise once the dice land and fall back at a failure, and nothing moves with reduced motion; right to left the cylinder is mirrored. Who picks, the rerolls and the failures in a row are the dashboard's own parts beside it. It needs RPG Engine 0.6.0 or later, the extension API 4.

## The odds

`npm run odds` prints how often a lock opens, simulated with the rules of `src/lock.ts`: at the first attempt, and before it jams, trying again without a rest.

| Who | DC 5 | DC 10 | DC 15 | DC 20 | DC 25 | DC 30 |
|---|---|---|---|---|---|---|
| Not proficient | 48% / 73% | 23% / 23% | 11% / 11% | 5% / 5% | 3% / 3% | 1% / 1% |
| Proficient, levels 1-4 | 93% / 100% | 80% / 100% | 67% / 98% | 55% / 94% | 43% / 88% | 33% / 78% |
| Proficient, levels 5-8 | 93% / 100% | 80% / 100% | 67% / 98% | 54% / 95% | 43% / 88% | 34% / 78% |
| Proficient, levels 13-16 | 92% / 100% | 80% / 100% | 67% / 98% | 54% / 95% | 43% / 88% | 34% / 78% |
| Rogue Dex +3, expertise, levels 1-4 | 100% / 100% | 98% / 100% | 94% / 99% | 86% / 97% | 77% / 95% | 68% / 91% |
| Rogue Dex +3, expertise, levels 5-8 | 100% / 100% | 98% / 100% | 94% / 100% | 87% / 99% | 77% / 98% | 68% / 96% |
| Rogue Dex +3, expertise, levels 13-16 | 100% / 100% | 98% / 100% | 94% / 100% | 86% / 100% | 77% / 99% | 68% / 98% |

## Tell us

A problem goes to this repository's [issues](https://github.com/stefanocaronia/rpg-engine-lockpicking/issues/new/choose); questions and ideas to RPG Engine's [Discussions](https://github.com/stefanocaronia/rpg-engine/discussions). This repository takes no pull requests: to add something to the game, make a package of your own, a [game system](https://github.com/stefanocaronia/rpg-engine/blob/main/docs/game-systems.md) or an [extension](https://github.com/stefanocaronia/rpg-engine/blob/main/docs/extensions.md), in a repository of yours.

## Develop and test

You need Node 24 or later, the engine for its test kit, `rpg-engine/testing`, and the 5e system its campaigns play, `@rpgengine/system-5e`, both devDependencies:

```sh
npm install
npm test
```

`npm test` builds `dist/` first: the kit runs the extension as the engine installs it. To test against an engine you are changing, link it: `npm link` in the engine's folder, then `npm link rpg-engine` here; or keep the engine beside this repository and run `npm run test:downstream` from it, which builds the engine and runs these tests against it. `npm run lint` checks the types.

## Playtests

`playtests/` holds a scenario an AI master and an AI player play with the extension, a night of locks in an old customs house, with a second start at the cells' door. It is played with the runner of the engine's repo, beside this one: its `start.md` says how.

## Publish

Raise `version` in `package.json`, commit, and push a tag `v<version>`: the workflow `publish.yml` checks, builds, tests and publishes to npm with Trusted Publishing, from the environment `release`.

## Licence

Lockpicking by complexity is adapted from [Bob World Builder's lockpicking minigame](https://www.youtube.com/watch?v=mUFjX2Hhw4A): the lock's complexity, the pool of d6 where a 1 resets the lock, and the rerolls by proficiency are his. Lockpicking by complexity, adapted by Stefano Caronia from Bob World Builder's lockpicking minigame, CC BY 4.0; its code is under MIT: see [LICENSE.md](LICENSE.md). Compatible with fifth edition.

It names pages of the System Reference Document 5.1, such as the typical DCs and the Lock, without copying their text. This work includes material taken from the System Reference Document 5.1 ("SRD 5.1") by Wizards of the Coast LLC and available at https://dnd.wizards.com/resources/systems-reference-document. The SRD 5.1 is licensed under the Creative Commons Attribution 4.0 International License available at https://creativecommons.org/licenses/by/4.0/legalcode.
