## Issues with installation on the Forge hosting service

Unfortunately the `Unofficial Daggerheart` System (aka `Daggerheart Core` or now `Daggerheart UO` used the same internal system ID as our system had. Due to the nature of the forge system that caused a lot of issues, the forge team is looking into it.

### Workaround

Install version `1.0.0` explicitly or use the manifest link https://github.com/Foundryborne/daggerheart/releases/download/1.0.0/system.json
then right-click and pin version 1.0.0 until there is a fix for it.

## When creating a new character the compendium browser is showing all the subclasses

This is unfortunately a known bug. The filtering is not currently working in the compendium browser

### Workaround

you can open the Subclass compendium, where they are sorted into folders for each class.

## I can't see the range on adversary attacks

The range is saved in the attack itself, you can see it by editing the adversary. It should have been displayed in the sidebar, but there is a bug that currently prevents this information from showing up. It will be fixed in the Care Package 1 patch.

### Workaround

No known Workarounds, but the upcoming Care Package 1 patch will fix it.


## Everything looks weird and I can't read text

The most likely cause is that you are using the "light" theme. We only support the "dark" theme currently, but will update the system in the future to support both.

### Workaround

Change the foundry theme from "light" to "dark"


## The rolls say Hit Point Damage, which is incorrect

We needed a way to differentiate between health damage and stress damage, as both are damage internally. The wording is not the best and this will be fixed in the care package 1 patch.

### Workaround

Currently no workaround, as it is just a display issue. Will be fixed in Care Package 1 patch.

## Other known issues

- Anything that has a cost (hope, stress, fear) should remove that resource, even if it does not have a mechanical action attached to it.
- Death Moves currently have to be rolled manually and are not yet automated
- When an adversary or player is defeated their token does not update to reflect that, only the portrait is getting an overlay. This will be fixed soon.
-Several display issues where names or description are not shown correctly and instead show a localization string.
  - this also applies to custom domains.
- An issue with the level up mechanic, where the next Tier options are not available if you level up multiple levels at the same time. As a Workaround you can level up 1 level individually.
- Several issues where there is an error message when selecting the multiclass option.
  - Some features are not correctly getting added - As a Workaround you can drag the same subclass onto the character sheet again after level up is complete
  - An error message is getting displayed. This can be ignored, as it might be related to the above issue.
  - An issue where the level filter does not work correctly for the chosen subclass domain.
- An issue that prevented the roll-able tables for Loot and Consumables to be included with the system.
  - You can manually create the roll tables from the Loot and Consumables compendium as a workaround.
- it is currently not possible to change a class or subclass after finishing character creation. This is intended, but the team is exploring if it is possible to allow this in the future.

### Wizard

- *Strange Patterns*: the value can be saved, but there is no automation attached to it yet
- *Face Your Fear*: currently has no mechanics attached to it, but you can simply add `1d10` in the situational bonus field when making the roll.

### Druid

- when having a shield equipped the beastform attack does not show up correctly. You can temporarily unequip the shield to make it show up. A fix is already in the works.