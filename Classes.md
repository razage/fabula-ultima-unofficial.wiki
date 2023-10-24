This page details some of the quirks associated with the classes in Fabula Ultima. It should help you figure out how to use various skills in the system, but you will still need to book to know what they do.

# Ace of Cards

The Ace of Cards is a class that was added in a bonus PDF available for free on the [creator's website](https://www.needgames.it/wp-content/uploads/2023/07/Fabula-Bonus-Ace-of-Cards.pdf). Its abilities allow it to be useful for physical and magic damage dealing builds. This class requires a lot of management and will be overwhelming for your GM, especially if multiple players want to use it. Make sure your GM is ok with that before using this class.

## Cards

The core feature of this class is using a specialized deck of cards. You can use a normal deck of cards, but certain ones will have to be removed. It would be easier to manage this by using a real deck of cards simultaneously, but this will require the GM to trust players doing so. If this is not feasible, Foundry can manage decks of cards, and information about that is below.

### Foundry

Each player with the Ace of Cards class will need a deck of elements, a hand, and a discard pile. I've created these in the compendium "Ace of Cards Support". You will probably want to organize these in folders if you have more than one Ace of Cards. The main problem is that the deck of elements will either be viewable to its owner (meaning they can see the order of the cards), or they won't be able to shuffle their own deck.

If you are ok with shuffling their decks, you'll want to set their permission to "limited" on the deck. Otherwise they should be made the "owner" of their discard pile and hand. If you don't mind them (potentially) viewing the order of the cards, just set all 3 to "owner" permissions.

# Arcanist

This is a core class. I normally don't make notes for core classes, but for my own sanity and to help you guys: Arcana is plural, Arcanum is singular.

## Skills

### Arcane Regeneration

This skill recovers HP when an Arcanum is summoned. Arcanum are not treated as NPCs in my system and nothing heals/hurts the player automatically, so this will need to be done manually.

### Bind and Summon

This skill allows the Arcanist to bind and summon Arcana. This section is hidden by default and unlocked when this skill is equipped. The Arcana section is under the Spells on the "Spells" tab.

When you click the edit button on an arcanum, it opens its item page which is mostly editable from the character sheet. Stuff under the effect tab is not editable on the character sheet due to Foundry's implementation of ActiveEffects. To customize that, you will have to create a new arcanum (under items) or drag the arcanum from the character sheet onto the sidebar, then edit it and drag it back to the character. That system modifies stats and resistances. If your arcanum does not need to do that, you can ignore the effects tab.

Arcana are supposed to be flavored towards your world. You may want to rename or reimagine the default ones accordingly. I added all of the ones from the book, which should act as good examples. The "Merge" effect is triggered by "equipping" the arcanum in question. This is done by clicking the checkbox on the character sheet. Dismiss effects are activated when you "unequip" an arcanum. These usually deal static damage or create some kind of effect. These are not handled automatically, so you will need to tell your GM what happens during combat.

### Emergency Arcanum

This skill reduces the MP cost of summoning Arcana when the player is in Crisis. Since spells do not automatically deduct Mind Points, the player will have to calculate this accordingly.

### Ritual Arcanism

Rituals are pretty much exclusively story-based and up to interpretation, so these are not handled by the system at all. You can go to the "Roll" tab on the character sheet to make your check and discuss with your GM what is/isn't allowed.

# Chanter
Due to the massive number of combinations between volume, key, and tone, I will not be adding shortcuts to the magichants. All damage and recovery amounts are static depending on die size, so there's no need for roll macros. Resistances, vulnerabilities, and statuses can be applied with existing conditions. Stat bonuses can be granted with the *Awaken* conditions.

# Chimerist

## Skills

### Consume

The system does not track HP/MP increases or decreases, so players will have to manage this MP regen manually. As well as making sure they have the right type of weapon.

### Ritual Chimerism

Rituals are pretty much exclusively story-based and up to interpretation, so these are not handled by the system at all. You can go to the "Roll" tab on the character sheet to make your check and discuss with your GM what is/isn't allowed.

### Spell Mimic

This skill lets the player steal spells from NPCs of the beast, monster, or plant type. There is a heroic skill that allows this skill to work on additional types. Players decide whether they want to use [INS + WLP] or [MIG + WLP] for the Magic Check, and this is automatically applied to all spells they steal. By default, the player can have [SL + 2] different spells, for a max of 12. They can also forget spells to learn new ones. The system does not limit the number of spells, so players will have to keep in mind how many of these spells they can actually have.

To facilitate this, the GM can drag a spell from the enemy in question to the player's character sheet. The player can then edit its parameters to match their own. For instance, the accuracy check _must_ be changed to whatever set of stats they originally selected (mentioned above.) The class should be set to whatever monster you got it from, for the sake of remembering that later.

# Commander
The Commander works fine in my system. It doesn't do anything that requires new implementation. My main note about the commander is that its abilities add "complexity" to combat for the GM and player, so be aware of that. It will give a player a lot of options that they will have to manage, but that can be fun for the right kind of player.

# Dancer

## Stat Bonus
Dancer is one of the few classes that gets to pick HP or MP as a bonus. I purposefully did not assign one or the other to the class. Simply edit the class (like how you do when you level up) and add 5 to the HP or MP box.

# Darkblade

## Skills

### Agony

This skill restores HP and MP to the player when they deal damage to an NPC they have a bond towards. Changes to HP and MP are not managed by the system, so players will need to apply this manually.

### Dark Blood

This skill gives you some resistances when you are in Crisis. Nothing toggles when you are in Crisis, so this needs to be managed manually. Players can go to the Effects tab and equip the "Dark Blood" spell effect to automatically apply this bonus.

### Shadow Strike

This skill allows the player to perform a special attack that does dark damage at the cost of some HP. All these rolls are possible to do with the character sheet, but there's not a shortcut to do so. HP changes are also not automated, so the player will have to adjust their HP accordingly. You could change the damage type of your weapon to dark temporarily, or you could just remember that it deals dark damage for this skill.

# Elementalist

## Skills

### Cataclysm

This skill allows the player to deal more damage with spells if they spend more MP, as long as they have an arcane weapon equipped. These adjustments could be displayed on the character sheet if the player wants to edit their spells, but ultimately this is handled manually.

### Magical Artillery

This skill gives you a bonus to your Magic Check based on its level if you have an arcane weapon equipped. This bonus can be applied in a couple of ways, but you'll need to verify that you have an arcane weapon manually. You can either edit your spells to have a +2 on accuracy, or you can go to the effects tab and add the `Magical Artillery` effect once for each skill rank you have.

### Ritual Elementalism

Rituals are pretty much exclusively story-based and up to interpretation, so these are not handled by the system at all. You can go to the "Roll" tab on the character sheet to make your check and discuss with your GM what is/isn't allowed.

### Spellblade

This skill lets you cast a spell through your weapon, using the weapon's accuracy check instead of your magic check. There are a lot of stipulations to which spells and what weapon types are allowed, and these must be verified manually. The easiest way to manage this would either be changing your spells to reflect this or creating a copy of each spell and having the copy reflect your weapon's accuracy check.

# Entropist

## Skills

### Absorb MP

This skill lets you recover MP when you take damage. Changes to HP/MP are not managed, so you will have to do this manually.

### Lucky Number

This skill lets you replace dice results with a stored number. This is not managed by the system, so you'll have to do it manually.

### Ritual Entropism

Rituals are pretty much exclusively story-based and up to interpretation, so these are not handled by the system at all. You can go to the "Roll" tab on the character sheet to make your check and discuss with your GM what is/isn't allowed.

# Fury

## Skills

### Adrenaline

This skill increases your damage dealt while in Crisis. Crisis is not a toggle in my system, so this has to be handled manually.

### Frenzy

This skill causes you to critically hit way more often with certain weapon types. Upon equipping this skill, the system will handle the rest.

### Provoke

This skill lets you make a check to "taunt" an enemy, forcing them to attack you and giving them the "enraged" debuff. I've added a spell called "Provoke" to handle this roll for you. You will have to adjust it based on your skill rank. It is **not** actually a spell, but this is the best way for me to add it in my system.

### Withstand

This skill lets you choose not to provide cover while Guarding and instead recover HP and increase your MIG or WLP by 1 die size. HP adjustments aren't managed so this will have to be done manually. The stat adjustment can be done by adding the "Awaken (MIG)" or "Awaken (WLP)" spell effect to your character on the effects tab.

# Guardian

## Skills

### Bodyguard

This skill lets you give another creature resistance to everything while using the Guard action. Since it applies to all types, there's no need to manage this within the system. Just remember to adjust **any** damage you take for its duration.

### Defensive Mastery

This skill reduces the damage a player takes as long as they're wearing martial armor or a shield. The system does not check to make sure that they are, nor does it lower numbers rolled by enemies. This is something the player will have to keep track of accordingly.

### Dual Shieldbearer

This ability allows players to equip two shields, gaining the defensive bonuses from both. In addition, they can attack with the dual shields as a **brawling** weapon. Any buffs to brawling weapons from other classes or items should apply to this. I was unable to figure out how to disable the shield attack by default, so all players will be able to do this from the beginning.

They also gain a bonus to their damage based on their current rank of "Defensive Mastery". I'm not able to automatically calculate this, but I did create a spell effect called "Shield Damage (+1)". Players can add this effect once for every rank of "Defensive Mastery" they have, and the damage will adjust accordingly. Alternatively, you can remember to change this on every shield that you get manually.

### Fortress

This skill increases the player's HP by 3 per rank. This is easily managed by going to the effects tab and adding the "HP +3" spell effect once for each rank they have.

# Loremaster

## Skills

### Focused

This gives you a bonus to your MP and to Open Checks using [INS + INS]. You can adjust your MP by adding the "MP +3" spell effect on the effects tab once for each rank of this skill. Open Checks would be rolled on the Roll tab, and you'll have to remember to enter your skill rank as a bonus before clicking the roll button.

### Knowledge is Power

This skill lets you swap out one of the stats on a weapon's accuracy check for INS. This can be done by modifying your weapons accordingly.

# Necromancer

The Necromancer is a class that was added in a bonus PDF available for free on the [creator's website](https://www.needgames.it/wp-content/uploads/2022/11/Fabula-Ultima-Bonus-01-Necromancer.pdf). Its abilities allow it to be useful for physical and magic damage dealing builds. The implications and theme of this class may make it not fit certain worlds, so be sure to ask your GM first.

## Grave Points

This is a resource used exclusively by the Necromancer for various abilities. It is hidden by default on the character sheet. To unlock this resource, you need to give the character the "Beyond the Realms of Death" skill. As the skill stipulates, you may never have more than [SL + 1] Grave Points, so the max a player can ever have is 6.

Due to how I handled this, I cannot dynamically adjust the max amount of GP. I set it to the max that's currently possible by default. GMs and players will have to keep in mind how many points they _actually_ can have at any given time.

## Skills

### Birth of the Cruel

This heroic skill lets the player revive a non-villain enemy (must be beast, humanoid, monster, or plant type) as their minion. It makes a bunch of adjustments, so the Game Master will have to adjust its stat block accordingly.

As part of this process, the player's maximum HP and MP will be decreased depending on the NPC's level. I handle this by adding the "HP and MP Penalty" spell effect to the character. The GM can make a copy of this effect and modify its numbers to be correct, then add it to the character. Due to how Foundry handles this, you cannot edit this number from the character sheet. If this UI seems too complicated, you can also add the effect more than once to reach the number you need. Each copy of the effect lowers HP and MP by 5.

### Pulse of Maggots

This heroic skill gives the player a bunch of resistances and a vulnerability, as long as they have at least 1 Grave Point. These are intended to override **ANY** other resistances they get from other items or effects. There may be some edge cases that I didn't account for, so please let me know if you find any strange combos that make this not work.

The skill does not activate these resistances when equipped. The player must go to the effects tab and add the "Pulse of Magics" spell effect. This will not be removed or added automatically, so players will have to manage that themselves.

# Orator

## Skills

### Condemn

This skill lets you make an opposed [INS + WLP] check to make your enemy lose MP and suffer a condition. This roll is managed by the "Condemn" spell, although it is **not** actually a spell. You will need to adjust the bonus to its accuracy check based on your skill rank.

### Encourage

This skill lets you heal another creature and give them a bonus of one die to a stat. The target will need to manually apply the heal. Then, they can equip the "Awaken (x)" spell effect on the effects tab depending on what stat you give them.

### My Trust in You

This skill lets you spend a Fabula point to allow another character to reroll or improve a check they made. If you have a bond with that character, you also recover MP. Both of these effects would need to be handled manually.

# Rogue

## Skills

### Cheap Shot

This skill lets you deal extra damage to a target if you are only hitting them and they have a status effect. This is not handled by the system, so you will have to remember to tell your GM about the bonus damage.

### Dodge

This skill gives you a bonus to defense as long as you aren't using armor or a shield. This restriction is not managed by the system, so keep that in mind. The stat adjustment can be applied with the "Defense +1" spell effect on the effects tab. Equip it multiple times, depending on your skill rank.

### Soul Steal

This skill allows you to recover some IP or get a treasure from an enemy if you succeed a [DEX + WLP] check. See the skill for more information, as there is a lot. I've added a spell "Soul Steal" to make rolling this skill very easy.

# Sharpshooter

## Skills

### Barrage

This skill allows you to add multi to an attack or increase it to multi (3). The easiest way to handle this skill would be to temporarily edit your weapon to be multi (2) or (3).

### Hawkeye

This skill allows you to gain a bonus to damage or gain a free attack with an [HR] of 0 if you use the Guard action and choose not to provide cover. The damage bonus or free attack would have to be done manually.

### Ranged Weapon Mastery

This skill increases your accuracy with ranged weapons. You can apply this bonus by adding the "Ranged Weapon Mastery (+1)" spell effect once for every rank you have.

# Spiritist

## Skill

### Healing Power

This skill increases healing while you have an arcane weapon equipped. The amount is based on skill level and bonds. This amount is not calculated by the sheet and you will have to remember the bonus when casting heals. Health adjustments are not handled by the system, so healing is manual regardless.

### Ritual Spiritism

Rituals are pretty much exclusively story-based and up to interpretation, so these are not handled by the system at all. You can go to the "Roll" tab on the character sheet to make your check and discuss with your GM what is/isn't allowed.

### Support Magic

This skill grants a bonus equal to bond strength to a character you have a bond with if you cast a spell with an arcane weapon on one or more allies. Spells don't directly "cast" on allies or NPCs in this system, so anything here would be handled manually.

### Vismagus

This skill lets you spend 2x the HP instead of MP to cast spell. HP and MP adjustments are not handled automatically, so this is done manually.

# Symbolist
To be added.

# Tinkerer

## Skills

### Gadgets

This skill lets you specialize in three different skills. Each skill has 3 levels, but you can only take this skill 5 times. You will take this skill and level it up accordingly, then pick your specialization skills and track their levels as well. I have creeated roll tables to make things easier to manage, but I do deviate slightly from the rules.

For example, the Alchemy skill has you roll 3 d20s and pick your favorites. I'm not sure how to implement something that flexible, so I've worded the skill as rolling "2 targets or 2 effects, and 1 of the other." So you still get 3 d20s, but you have to choose which you want more flexibility with ahead of time.

#### Magitech Override

This is implemented as a spell. Add it to your spells tab for convenience.

#### Magicannon

This is implemented as a weapon. Equip and and change the damage type to match your selection.

#### Magispheres

This isn't directly implemented. You should go to your spell tab and select however many spells you're allowed to have. You'll have to make a note or remember that each of those spells **also** costs 2 Inventory Points to use.

### Potion Rain

This skill allows potions you create to affect up to 3 creatures for half the benefit. HP and MP adjustments are not handled by the system, so this must be done manually.

### Secret Formula

This skill increases the effect of any created potions, magispheres, or elemental shards. HP and MP adjustments are not handled by the system, so this must be done manually.

### Visionary

This skill gives you some free value on Projects and daily progression. Projects would be story-oriented in nature, for the most part, so this should be handled manually.

# Wayfarer

## Skills

### Faithful Companion

This skill gives you a pet, with a bunch of stipulations. The GM will need to create a companion actor and assign it to you. The sheet will manage HP and MP correctly.

### Resourceful

This skill causes you to regain IP while traveling. IP adjustments aren't done automatically, so this needs to be handled manually.

### Treasure Hunter

This skill makes you have discoveries more often. This is mainly a story thing, so it is handled manually.

### Well-Traveled

This skill reduces your travel roll die by one size. This roll isn't automated, so you'll just have to remember which die to roll.

# Weaponmaster

## Skills

### Bladestorm

This skill lets you spend 10 MP to do a multi attack or increase your multi by 1. You can temporarily change your weapon to reflect the correct multi level and deduct the MP manually.

### Bone Crusher

This skill lets you choose to do no damage with an attack to instead do something else. You will have to make an attack as normal, and just note that the damage number isn't applied.

### Breach

This skill lets you choose to deal no damage with a free attack against a single target. For doing so, you can either destroy their armor, destroy their shield, or make them take extra damage from all additional attacks before your next turn. None of this is managed, so you will have to do things manually. The GM can delete the armor and/or shield on the enemy, if they have one. If not, you'll have to remember the bonus damage for all the following attacks.

### Counterattack

This skill lets you make a free attack if the enemy hits or misses you with an even number for their accuracy check. This isn't automated, so you'll have to click the roll button on your equipped melee weapon. You will have to expand the result so you know what your [HR] is, since that has to be 0 for this skill.

### Melee Weapon Mastery

This skill increased your accuracy with melee weapons. The bonus is applied by adding the "Melee Weapon Mastery" spell effect under the effects tab. You should apply it once per skill rank.
