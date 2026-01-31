# [Homebrew Source](https://drive.google.com/file/d/1J63hge5G9j-mBwTZoYMCjfpiOA4KZdgP/view?usp=drive_link) 

Check out the [Showcase](https://youtu.be/anTNewU_SfU)!

[![Void Combat Showcase](https://img.youtube.com/vi/anTNewU_SfU/hqdefault.jpg)](https://youtu.be/anTNewU_SfU)

Void Combat is automated as much as it can, based on the homebrew source. Please check the homebrew first before making issues that something is not working.

# Hex Maps
![Hex map](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/hexmap.webp)

Void combat takes place on Hexes. It should work no matter if the hexes are row or column. If squares are used, many QoL and features will not work properly, so be advised.

# Ship Sheet
![Main Sheet](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/mainsheet.webp)

Each Voidship is represented by the Ship Sheet.

## Header

![Header Sheet](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/headersheet.webp)

At top you have the name and image representing the Actor (Ship). Two things will always be here - Ship Type and Faction. You can set Ship Type in Modifiers tab, while Faction you can either write in manually or drag a Faction item onto the sheet. Ship Hull will only show up if a Ship Hull Item was dropped onto the sheet, you can only have one of those thus dropping another will overwrite what is there and recalculate things. If you don't want to create a hull for every ship, you can edit values in Modifiers tab to make it easier and quicker. Fate Points show up only if Ship is Fated option is selected in Modifiers tab. These points are automatically used like normal Fate Points, but their maximum is set in the Modifiers tab.

### Movement
![Movement Points](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/movementpoints.webp)

Each ship (except for stations) have Movement Points. The divider shows how many Movement Points the ship needs to use before ending its turn (for odd number of points - this can be changed in the module settings). There are three buttons here - Movement Preview, Movement Toggle and Reset Movement. Last is self-explanatory. These points are also reset on the start of the ship's turn in combat. Movement Points aren't used outside of Combat. You can click on the pips (left or right) to add or remove points.

![Movement Preview](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/movementpreview.webp)

If you click Movement Preview or Movement Toggle, the token in the active scene will show movement range of the Ship, based on its Movement Actions and Turn Rating. It doesn't take into consideration things like Zones with more costly movement nor if the ship's movement is cheaper. Movement Preview will disappear after two seconds, after that you can use it again.

Movement Toggle will stay and allows you to click on the field. If you click anywhere else than the highlighted hexes, it will toggle out. Otherwise it will move the ship one by one through the hexes. It might not turn the way you want, if you want a specific location, so for more precise movement, do smaller movements. Here, Turn Rating has a hidden variable, that is counted when Movement Toggle is used to know how many hexes the ship needs to move before being able to turn again. Also, in Actor Settings you can point to a file that can be played when movement is made.

### Action Points

![Action Points](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/actionpoints.webp)

Action Points are used when using Actions like Scan or Reload. Reset button is here as well. These points reset on the start of the ship's turn in Combat. You can click on the pips (left or right) to add or remove points.

### Skills
![Skills](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/skills.webp)

These are the Skills the ship has that either are typical (they will always show up) or are different than the ship's Crew Rating. You can add modifiers or advances in the Modifiers tab or by adding them through Roles - Ship Members. You can test them by clicking on them.

## Ship Tab

Here we have three things - Ship's Stats, Crew Traits and Ship Members.

![Ship Stats](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/shipstats.webp)

Here you can see the Ship's Stats. Two things are here - Crew Rating and Crew Experience. Crew Rating can be changed here (and in the modifiers tab). Crew Experience will show up only if Ship has Experience is checked. Crew Experience isn't automated except for simple calculation.

![Crew Traits](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/crewtraits.webp)

These show up only if there are any. Cost of getting one is not automated.

![Ship Members](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/shipmembers.webp)

These show up only if there are any. Clicking on one will pop up the sheet.

## Combat Tab

![Combat Tab](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/combattab.webp)

This is the Combat tab. It will always default to this tab. Here most combat actions will take place. Also, Critical/Catastrophic Damage items will show up here.

![Actions](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/actions.webp) ![ActionMinions](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/actionsminion.webp)

Ship can perform Actions. Each will have represented Cost next to the name. After a test is made, a chat message with options will show up (if any). Some of these actions require targets (like Boarding) or additional requirements (Ramming requires you to be in a line to the target). Silent Running and Seek isn't fully automated to not reveal too much about the hidden enemies that the GM might have.

![Ship Combat Stats](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/shipcombatstats.webp)

Each ship has combat stats represented here - Hull, OnFire! stacks, Fatigue/Morale, Shields and Armour. The button next to the Hull is Defy Death, shows up only if the Ship has the Defy Death option. If a ship has Armour or Shields set to Average, it will show up here as well. If a ship is Fatigued or Riots (due to Fatigue) it will show up under Fatigue.

![Weapon Locations](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/weaponlocations.webp)

Each ship has a Weapon Configuration, here you can set where what weapon goes. Sheet doesn't take into account restrictions - like only allowing certain weapons to be in Prow location, so please be advised. Each weapon will have its buttons here to be used in combat. Also, there isn't a limit or information if a weapon was used this moment in combat, so the user will need to remember that.

![MacroLances](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/macro.webp) ![MacroButtons](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/macrolancesbuttons.webp)

Macrobatteries and Lances share the same buttons. Attack and two preview. Attack needs a target to work and will take into consideration things like range but not if the target is in the cone of attack (like prow cone of 30 degrees), you need to check for that with Preview. Preview will show how far and what cone a weapon can shoot, while the half button will halve the range to see when you get the bonus for half range.

![LandingBay](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/landingbay.webp) ![LandingBayButtons](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/landingbaybuttons.webp)

Voidcraft aren't fully supported. Please use some tokens like vehicle sheets to represent them on the scene.

Here you can: Launch a Squadron (only sets the weapon to be reloaded), Dogfight Test (make a test against enemy Voidship for the Fighter Dogfight test), Escort Voidship (target yourself to grant the Escort Voidship condition - targeting others will require to be used by the GM (due to permissions)), Bomber Run Test (make a test to commence a Bomber Run on target voidship), Assault Boarding Test (make a test to commence an Assault Boarding on target voidship) and Reload Squadrons Test (requires Action Points to use).

![TorpedoBay](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/torpedobay.webp) ![TorpedoButt](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/torpedobaybuttons.webp)

Voidcraft aren't fully supported. Please use some tokens like vehicle sheets to represent them on the scene.

Here you can: Launch a Torpedo Salvo (only sets the weapon to be reloaded), Torpedo Salvo Test (make a test against enemy Voidship) and Reload Torpedoes (requires Action Points to use). Salvos are used when a Torpedo Salvo Test is made.

![NovaCannon](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/novacannonbuttons.webp)

This isn't in the homebrew, but was added for future and those that want to use it. Nova Cannons can only be installed in Prow or Keel locations and have a minimum range of 6 hexes with typically a maximum of 40. You make a test (using the first button) without targeting anybody (which is a Hard (-20) test). If you succeed, the weapon explodes in chosen hex, hitting those in it and next to it. This uses Zones, so you need to create a specific zone that encompasses these spots. Then you select to add the effect to the Zone from the chat. If you failed the test, the missile stil launches and explodes, but where it does depends on the amount of -SL (in hexes) and a d10 roll (odds it goes forward, even goes backward), thus a -3SL with 6 means it exploded three hexes before your target. When the damage is applied (to a random location), if Hull damage was done, the Nova Cannon can also deal Critical Damage - the only weapon capable of doing this. Also, the weapon requires a Reload each time it is used.

## Roles Tab

![RoleTab](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/roletab.webp)

This shows up only if there are any Roles on the Ship. Here you can make tests with Ship Roles and assign Ship Members to them. When a Ship Role Test is made, it will reset the Cooldown, which goes up at the start of the ship's turn in combat (or if you click or right click the Cooldown). If there are no Ship Members, the Assign button will not show up, otherwise you can assign someone and Skill/Specialization fields will show up. You can select a Skill here and it will apply that character's skill Advances to the Ship, as well as Specialization Advances if they have any in that Skill (Specialization). Only the highest is taken from all Roles.

## Components Tab

![ComponentsTab](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/componentstab.webp)

This shows p only if there are any Components on the Ship. Here you can see how many Ship Points the ship is worth and how much Space the components (or others) use up. Essential Components must be swapped, as there can only be one of the subtype (like only one Bridge). Supplemental are divided by Combat and NonCombat. The pips indicate the cost in Ship Points.

## Modifiers Tab

![Modifiers](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/modifierstab1.webp)

![Modifiers2](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/modifierstab2.webp)

You can change values here to modify the ship however you like, especially if you do not use a Hull. Each option has a tooltip to indicate what it does. These changes can be modified by things like components. Also, you can add/modify/remove Bonuses - these are granted by various automations but you can do whatever you want with them.

## Effects Tab

![EffectsTab](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/effectstab.webp)

Typical Effects tab from other sheets. However, with the change that it has Conditions for the Ship - Evasive Maneuvers, Silent Running and Escort Voidship (Fighter). Each granting the bonuses/penalties connected to them. You can even specify the SL penalty for Evasive Maneuvers. Only Escort Voidship can be taken more than once.

# Ship Parts
![shippart](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/shipparts.webp)

Each item for the Ship is made from a single class item - Ship Part, which has a type - weapon, hull, component, etc. The type cannot be changed when its added to a Ship to not cause issues.

# Actor Settings
![Actor Settings](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/actorsettings.webp)

In Actor Settings, in the header bar, you can change specific Actor's automation as well as adding path to a sound that is used for Movement (when using the button).

# Module Settings
![Module Settings](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/modulesettngs.webp)

In Game Settings, you can set changes to how certain things are handled in the automation like should Size be added to damage, etc. Also, this shows the Critical and Catastrophic Damage tables. You need to import them into the world for them to work.

# Test Dialog
![Test Dialog](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/testdalog.webp)

Each Test Dialog can have special options (like Half Range or choosing how many Squadrons are nearby in Dogfight). The main one shows either one (yours) or two (if you targeted someone before clicking) ships with corresponding buttons for Detection, Evasion or Turret Ratings (target values will reduce the Modifier).

# Chat Messages
![Msg1](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/message1.webp) ![Msg2](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/message2.webp) ![Msg3](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/message3.webp) ![Msg4](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/message4.webp) ![Msg5](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/message5.webp) ![Msg6](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/message6.webp) ![Msg7](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/message7.webp) ![Msg8](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/message8.webp) ![Msg9](https://github.com/Havoclivekiller/ImpMal-rTIM/blob/main/images/voidcombat/message9.webp)

When an Action is made, most of them will have an Voidship Options message show up in chat that you can click. Those that target other ships can only be used by the GM (due to permissions). Others like Roles will have their automation tied to tests and buttons on the sheet (next to them), so you will need to fiddle around. 

# Scripting
There is an additional option - Voidship Options which is for Actions, it is called before VoidshipMessage is posted. You can check the `voidship-message-model.js` to see what options are handled by which Action. You can also check the `active-effects.js` to see examples for this as well as for others.