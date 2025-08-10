## Issues with installation on the Forge hosting service

Unfortunately the `Unofficial Daggerheart` System (aka `Daggerheart Core` or now `Daggerheart UO` used the same internal system ID as our system had. Due to the nature of the forge system that caused a lot of issues, the forge team is looking into it.

### Workaround

Install version `1.0.0` explicitly or use the manifest link https://github.com/Foundryborne/daggerheart/releases/download/1.0.0/system.json
then right-click and pin version 1.0.0 until there is a fix for it.

## Players unable to roll Damage

In order for players to make Damage rolls (not just attack rolls) they need to have the Character actor claimed in the player setup.

This is a default Foundry functionality. They should get prompted to pick their characters on the first login, or they can right-click their names in the user list (bottom left corner)

<img width="229" height="135" alt="image" src="https://github.com/user-attachments/assets/77911686-7c39-4da8-af06-cfa4b3cb2f9e" />

 and select `User configuration`

<img width="473" height="260" alt="image" src="https://github.com/user-attachments/assets/415312a2-4879-4f02-b37b-a732dc8f25f4" />


## Other known issues

- Anything that has a cost (hope, stress, fear) should remove that resource, even if it does not have a mechanical action attached to it.
- Death Moves currently have to be rolled manually and are not yet automated.
- Tag team rolls are not currently automated as we first need to implement a way for the players to choose which roll to use.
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
- It is currently not possible to change a class or subclass after finishing character creation. This is intended, but the team is exploring if it is possible to allow this in the future.
- An issue where the Subclasses are not filtered in the Compendium Browser during character creation. We are working on a fix for this.
  - As a workaround you can open the Subclasses Compendium and drag in the subclass item from there. In the compendium subclasses are sorted into folders for each class.
- An issue that prevents adversaries main attacks stats to be displayed in the sidebar (like Range). This will be fixed in the Care Package 1 patch.
- The system currently displays some sheets and windows incorrectly when the "light" theme is selected in Foundry. This makes some texts hard to read.
  - Please set your Foundry theme to "dark" until we fully support the "light" theme as well.
- An issue where damage rolls say that they deal x Hit Points damage instead of just x Damage.
  - This is just a display issue, the mechanics are working correctly. It will be fixed in the Care Package 1 patch.
- An issue where all portraits are centered on character, adversary and companion sheets, leading to cut off artwork in some cases.
  - A fix for this is already being implemented and will ship with the Care Package 1 patch.
  - As a workaround please make sure you use a square image as the portrait.
- An issue where in some cases dice rolls are not showing up in chat for all users until they reload the page.
  - This issue is currently being investigated and seems to be related to the Dice So Nice integration. If you have this bug appear without having the Dice So Nice module *installed* please let us know!
- It is currently not possible to use custom icons for the fear tracker, only the 2 default options are available.
  - We are planning to provide more options, including a fully custom icon option, in the future.
- An issue where all flying creatures difficulty keeps raising every time their adversary sheet is being opened.


### Wizard

- *Strange Patterns*: the value can be saved, but there is no automation attached to it yet
- *Face Your Fear*: currently has no mechanics attached to it, but you can simply add `1d10` in the situational bonus field when making the roll.
- An issue where a School of Knowledge Wizard can only choose two domain cards on character creation.
  - As a workaround you can add additional Domain Cards to the character sheet manually.
- An issue with Homebrew Domains where the icon is not displayed, and instead a grey square is shown.
  - Currently only images with a transparent background are supported, either png or svg files. You can find a bunch in Foundrys Core Files under `icons/svg/`

### Druid

- when having a shield equipped the beastform attack does not show up correctly.
  - You can temporarily unequip the shield to make it show up. A fix is already in the works.
- An issue with Beastforms being dropped not returning the player character to their previous state, leaving features on the player and their token transformed.
  - This seems to be caused if the player character token or beast form token is set to a wildcard image. As a workaround please set to a singular image instead.

### Warrior

- An issue where Warriors can only select a single 2-Hand weapon during character creation.
  - It is currently not possible to ignore weapon burden while in character creation. As a Workaround you can add the desired weapons manually.