# Data Structure
```json
{
	"schemaVersion" : "A number that would be used by a migration system, if I had one.",
	"accessories": [
		"An array of Accessory objects representing items of the accessory type."
	],
	"armor": [
		"An array of Armor objects representing items of the armor type."
	],
	"attributes": {
		"dexterity": {
			"name": "A string representing the name of the attribute.",
			"base": "An integer representing the base stat, without modifiers. Clamped to 6-12.",
			"bonus": "An integer that gets applied to the base stat. Can be negative.",
			"current": "An integer representing the calculated stat value. Includes base and bonus and is clamped to 6-12."
		},
		"insight": {
			"name": "A string representing the name of the attribute.",
			"base": "An integer representing the base stat, without modifiers. Clamped to 6-12.",
			"bonus": "An integer that gets applied to the base stat. Can be negative.",
			"current": "An integer representing the calculated stat value. Includes base and bonus and is clamped to 6-12."
		},
		"might": {
			"name": "A string representing the name of the attribute.",
			"base": "An integer representing the base stat, without modifiers. Clamped to 6-12.",
			"bonus": "An integer that gets applied to the base stat. Can be negative.",
			"current": "An integer representing the calculated stat value. Includes base and bonus and is clamped to 6-12."
		},
		"willpower": {
			"name": "A string representing the name of the attribute.",
			"base": "An integer representing the base stat, without modifiers. Clamped to 6-12.",
			"bonus": "An integer that gets applied to the base stat. Can be negative.",
			"current": "An integer representing the calculated stat value. Includes base and bonus and is clamped to 6-12."
		},
	},
	"bonuses": {
		"accuracy": {
			"physical": "An integer giving a bonus to accuracy checks for all weapons.",
			"magic": "An integer giving a bonus to magic checks for all spells.",
			"arcane": "An integer giving a bonus to accuracy checks for arcane weapons.",
			"bow": "An integer giving a bonus to accuracy checks for bow weapons.",
			"brawling": "An integer giving a bonus to accuracy checks for brawling weapons. This also applies to dual shields for guardians.",
			"dagger": "An integer giving a bonus to accuracy checks for dagger weapons.",
			"firearm": "An integer giving a bonus to accuracy checks for firearms weapons.",
			"flail": "An integer giving a bonus to accuracy checks for flail weapons.",
			"heavy": "An integer giving a bonus to accuracy checks for heavy weapons.",
			"shield": "An integer giving a bonus to accuracy checks for shield weapons only.",
			"spear": "An integer giving a bonus to accuracy checks for spear weapons.",
			"sword": "An integer giving a bonus to accuracy checks for sword weapons.",
			"thrown": "An integer giving a bonus to accuracy checks for thrown weapons."
		},
		"damage": {
			"physical": "An integer giving a bonus to damage for all weapons.",
			"magic": "An integer giving a bonus to damage for all spells.",
			"arcane": "An integer giving a bonus to damage for arcane weapons.",
			"bow": "An integer giving a bonus to damage for bow weapons.",
			"brawling": "An integer giving a bonus to damage for brawling weapons. This also applies to dual shields for guardians.",
			"dagger": "An integer giving a bonus to damage for dagger weapons.",
			"firearm": "An integer giving a bonus to damage for firearms weapons.",
			"flail": "An integer giving a bonus to damage for flail weapons.",
			"heavy": "An integer giving a bonus to damage for heavy weapons.",
			"shield": "An integer giving a bonus to damage for shield weapons only.",
			"spear": "An integer giving a bonus to damage for spear weapons.",
			"sword": "An integer giving a bonus to damage for sword weapons.",
			"thrown": "An integer giving a bonus to damage for thrown weapons."
		}
	},
	"defenses": {
		"physical": {
			"base": "An integer representing the player's unmodified defense. This is either their DEX die or the value from their armor.",
			"bonus": "An integer that provides a modifier to the player's defense. It can be negative technically.",
			"value": "The calculated total of the player's defense. Includes base and bonus."
		},
		"magic": {
			"base": "An integer representing the player's unmodified magic defense. This is either their INS die or the value from their armor.",
			"bonus": "An integer that provides a modifier to the player's magic defense. It can be negative technically.",
			"value": "The calculated total of the player's magic defense. Includes base and bonus."
		}
	},
	"hp": {
		"value": "The current value of the resource. This is adjusted by the player as they take damage.",
		"max": "The max value for this resource. The value is clamped between 0 and this number.",
		"crisis": "An integer representing half of the player's max HP.",
		"bonus": "An integer that is added to the max of this resource."
	},
	"mp": {
		"value": "The current value of the resource. This is adjusted by the player as they use spells or skills.",
		"max": "The max value for this resource. The value is clamped between 0 and this number.",
		"bonus": "An integer that is added to the max of this resource."
	},
	"ip": {
		"value": "The current value of the resource. This is adjusted by the player as they create items.",
		"max": "The max value for this resource. The value is clamped between 0 and this number.",
		"bonus": "An integer that is added to the max of this resource."
	},
	"gp": {
		"enabled": "A boolean that controls whether GP is shown on the character sheet.",
		"value": "The current value of the resource. This is adjusted by the player as they gain or use GP.",
		"max": "The max value for this resource. The value is clamped between 0 and this number.",
	},
	"statuses": {
		"slow": {
			"active": "(DEPRECATED) A boolean that tracks if the status is currently on the player.",
			"immune": "A boolean that changes the character sheet if they're immune to this status."
		},
		"dazed": {
			"active": "(DEPRECATED) A boolean that tracks if the status is currently on the player.",
			"immune": "A boolean that changes the character sheet if they're immune to this status."
		},
		"weak": {
			"active": "(DEPRECATED) A boolean that tracks if the status is currently on the player.",
			"immune": "A boolean that changes the character sheet if they're immune to this status."
		},
		"shaken": {
			"active": "(DEPRECATED) A boolean that tracks if the status is currently on the player.",
			"immune": "A boolean that changes the character sheet if they're immune to this status."
		},
		"enraged": {
			"active": "(DEPRECATED) A boolean that tracks if the status is currently on the player.",
			"immune": "A boolean that changes the character sheet if they're immune to this status."
		},
		"poisoned": {
			"active": "(DEPRECATED) A boolean that tracks if the status is currently on the player.",
			"immune": "A boolean that changes the character sheet if they're immune to this status."
		},
		"crisis": "(DEPRECATED) A boolean determining if the player is at half health or lower."
	},
	"resistances": {
		"air": "An integer between -1 and 3 for how much damage this element should deal. The order is vulnerable, standard, resistant, immune, absorb.",
		"bolt": "An integer between -1 and 3 for how much damage this element should deal. The order is vulnerable, standard, resistant, immune, absorb.",
		"dark": "An integer between -1 and 3 for how much damage this element should deal. The order is vulnerable, standard, resistant, immune, absorb.",
		"earth": "An integer between -1 and 3 for how much damage this element should deal. The order is vulnerable, standard, resistant, immune, absorb.",
		"fire": "An integer between -1 and 3 for how much damage this element should deal. The order is vulnerable, standard, resistant, immune, absorb.",
		"ice": "An integer between -1 and 3 for how much damage this element should deal. The order is vulnerable, standard, resistant, immune, absorb.",
		"light": "An integer between -1 and 3 for how much damage this element should deal. The order is vulnerable, standard, resistant, immune, absorb.",
		"physical": "An integer between -1 and 3 for how much damage this element should deal. The order is vulnerable, standard, resistant, immune, absorb.",
		"poison": "An integer between -1 and 3 for how much damage this element should deal. The order is vulnerable, standard, resistant, immune, absorb."
	},
	"pronouns": "A string representing whatever the player input.",
	"identity": "A string representing whatever the player input.",
	"theme": "A string representing whatever the player input.",
	"origin": "A string representing whatever the player input.",
	"isLeader": "A boolean used by the party sheet to determine the group leader.",
	"canSummon": "A boolean used by the character sheet to determine if a section for Arcana needs to be added.",
	"hasFrenzy": "A boolean that changes how critical hits are determined with certain weapons.",
	"fabulaPoints": "An integer representing how many fabula points the player has.",
	"initiativeMod": "The calculated initiative modifier, including all bonuses and penalties.",
	"rituals": {
		"arcanism": "A boolean representing if the player has this ritual type.",
		"chimerism": "A boolean representing if the player has this ritual type.",
		"elementalism": "A boolean representing if the player has this ritual type.",
		"entropism": "A boolean representing if the player has this ritual type.",
		"ritualism": "A boolean representing if the player has this ritual type.",
		"spiritism": "A boolean representing if the player has this ritual type."
	},
	"martial": {
		"melee": "A boolean representing if the player can use that type of equipment.",
		"ranged": "A boolean representing if the player can use that type of equipment.",
		"armor": "A boolean representing if the player can use that type of equipment.",
		"shields": "A boolean representing if the player can use that type of equipment.",
	},
	"characterLevel": "An integer calculated by adding up all the class levels a player has."
	"arcanum": [
		"An array of Arcanum objects, representing items of the arcanum type."
	],
	"bonds": [
		"An array of Bond objects representing items of the bond type."
	],
	"classes": [
		"An array of Class objects representing items of the class type."
	],
	"skills": [
		"An array of Skill objects representing items of the skill type."
	],
	"spells": [
		"An array of Spell objects representing items of the spell type."
	],
	"consumables": [
		"An array of Consumable objects representing items of the consumable type. These are typically created automatically."
	],
	"zenit": "An integer representing the currency the player has."
	"notes": "Any random notes the player enters on their sheet. This field is enriched, so HTML tags may be present."
}
```
## Modifying Stats or Resistances
Any adjustments you want to do with ActiveEffects should modify the `bonus` field for whatever you're trying change. You can subtract from this number if you are trying to apply a penalty. 

Resistances should be adjusted by setting the number exactly. For example, if you want to gain resistance, you should select `upgrade` as the mode and set the value to 1. If you have an item like the Magma Ring, where it gives fire immunity and ice vulnerability while wearing it that cannot be changed, you should use `override` mode and set fire to 2 and ice to -1.