## Issues with installation on the Forge hosting service

Unfortunately the `Unofficial Daggerheart` System (aka `Daggerheart Core` or now `Daggerheart UO` used the same internal system ID as our system had. Due to the nature of the forge system that caused a lot of issues, the forge team is looking into it.

### Workaround

Install version `1.0.0` explicitely or use the manifest link https://github.com/Foundryborne/daggerheart/releases/download/1.0.0/system.json
then right-click and pin version 1.0.0 until there is a fix for it.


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