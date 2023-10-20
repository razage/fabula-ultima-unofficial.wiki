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

# Chimerist

## Skills

### Consume

The system does not track HP/MP increases or decreases, so players will have to manage this MP regen manually. As well as making sure they have the right type of weapon.

### Ritual Chimerism

Rituals are pretty much exclusively story-based and up to interpretation, so these are not handled by the system at all. You can go to the "Roll" tab on the character sheet to make your check and discuss with your GM what is/isn't allowed.

### Spell Mimic

This skill lets the player steal spells from NPCs of the beast, monster, or plant type. There is a heroic skill that allows this skill to work on additional types. Players decide whether they want to use [INS + WLP] or [MIG + WLP] for the Magic Check, and this is automatically applied to all spells they steal. By default, the player can have [SL + 2] different spells, for a max of 12. They can also forget spells to learn new ones. The system does not limit the number of spells, so players will have to keep in mind how many of these spells they can actually have.

To facilitate this, the GM can drag a spell from the enemy in question to the player's character sheet. The player can then edit its parameters to match their own. For instance, the accuracy check _must_ be changed to whatever set of stats they originally selected (mentioned above.) The class should be set to whatever monster you got it from, for the sake of remembering that later.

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

