The Daggerheart system offers chat commands and text enrichment.

## Chat Commands
Chat commands are text you write to make something happen.

### Duality Roll
This command performs a Duality roll with various optional parameters that can be used together.
* `/dr` - Rolls a Duality Roll.
* `/dr difficulty=12` - Rolls a Duality Roll with difficulty 12.
* `/dr trait=strength` - Rolls a Strength Check Duality Roll.
* `/dr reaction=true` - Rolls a Duality Roll preset as a reaction.
* `/dr advantage=true` - Rolls a Duality Roll with advantage (d6).
* `/dr disadvantage=true` - Rolls a Duality Roll with disadvantage (d6).
* `/dr grantResources=true` Rolls a Duality Roll using hope/fear automation if active.

### Fate Roll (Not released yet)
This command performs a Fate roll.
* `/fr` or `fr type=hope` - Rolls a Hope Fate Roll.
* `/fr type=fear` - Rolls a Fear Hope Roll.

## Text Enrichment
Text enrichment is when you write something, and it's transformed into something useful in that text. This works in any text, such as chat, journals, item descriptions etc.

### Duality Button
This enrichment makes a Duality Roll button. Clicking this button performs a Duality Roll with various optional parameters (see the Duality Roll chat command for details).
* `[[/dr]]`
* `[[/dr trait=strength difficulty=14 grantResources=true]]`
* `[[/dr reaction=true trait=instinct difficulty=16]]{Petryifying Gaze}` - A reaction button with a flavor label.

### Fate Button (Not released yet)
This enrichment makes a Fate Roll Buttons. Clicking this button performs a Fate Roll.
* `[[/fr]]`
* `[[/fr type=fear]]{Your Doom Is Near}` - A Fear Fate Roll with a flavor label.

### Template
This enrichment makes a Template button. Clicking this button creates a Template for you to place on the canvas.
* Types: `circle`,`cone`, `inFront`, `rect`, `ray`
* Range: `Melee`,`VeryClose`,`Close`,`Far`,`VeryFar`. Alternatively: `m`,`vc`,`c`,`f`,`vf`.
* `@Template[type:circle|range:close]` - Creates a Circle Template with range Close. 

### Damage
This enrichment makes a Damage button. Clicking this button will roll damage.
* Types: `physical`, `magical`
* `@Damage[type:physical|value:1d6]` - Rolls 1d6 physical damage.
* `@Damage[type:[physical,magical]|value:4d8+5]` - Rolls 4d8+5 damage with types physical and magical.