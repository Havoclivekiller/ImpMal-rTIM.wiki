# [Homebrew Source](https://drive.google.com/file/d/1J63hge5G9j-mBwTZoYMCjfpiOA4KZdgP/view?usp=drive_link) 

Void Combat is automated as much as it can, based on the homebrew source. Please check the homebrew first before making issues that something is not working.

# Hex Maps
[Hex map]

Void combat takes place on Hexes. It should work no matter if the hexes are row or column. If squares are used, many QoL and features will not work properly, so be advised.

# Ship Sheet
[Main Sheet]

Each Voidship is represented by the Ship Sheet.

## Header

[Header Sheet]

At top you have the name and image representing the Actor (Ship). Two things will always be here - Ship Type and Faction. You can set Ship Type in Modifiers tab, while Faction you can either write in manually or drag a Faction item onto the sheet. Ship Hull will only show up if a Ship Hull Item was dropped onto the sheet, you can only have one of those thus dropping another will overwrite what is there and recalculate things. If you don't want to create a hull for every ship, you can edit values in Modifiers tab to make it easier and quicker. Fate Points show up only if Ship is Fated option is selected in Modifiers tab. These points are automatically used like normal Fate Points, but their maximum is set in the Modifiers tab.

### Movement
[Movement Points]

Each ship (except for stations) have Movement Points. The divider shows how many Movement Points the ship needs to use before ending its turn (for odd number of points - this can be changed in the module settings). There are three buttons here - Movement Preview, Movement Toggle and Reset Movement. Last is self-explanatory. These points are also reset on the start of the ship's turn in combat. Movement Points aren't used outside of Combat. You can click on the pips (left or right) to add or remove points.

[Movement Preview]

If you click Movement Preview or Movement Toggle, the token in the active scene will show movement range of the Ship, based on its Movement Actions and Turn Rating. It doesn't take into consideration things like Zones with more costly movement nor if the ship's movement is cheaper. Movement Preview will disappear after two seconds, after that you can use it again.

Movement Toggle will stay and allows you to click on the field. If you click anywhere else than the highlighted hexes, it will toggle out. Otherwise it will move the ship one by one through the hexes. It might not turn the way you want, if you want a specific location, so for more precise movement, do smaller movements. Here, Turn Rating has a hidden variable, that is counted when Movement Toggle is used to know how many hexes the ship needs to move before being able to turn again. Also, in Actor Settings you can point to a file that can be played when movement is made.

### Action Points

[Action Points]

Action Points are used when using Actions like Scan or Reload. Reset button is here as well. These points reset on the start of the ship's turn in Combat. You can click on the pips (left or right) to add or remove points.

### Skills
These are the Skills the ship has that either are typical (they will always show up) or are different than the ship's Crew Rating. You can add modifiers or advances in the Modifiers tab or by adding them through Roles - Ship Members. You can test them by clicking on them.

## Ship Tab

Here we have three things - Ship's Stats, Crew Traits and Ship Members.

[Ship Stats]

Here you can see the Ship's Stats. Two things are here - Crew Rating and Crew Experience. Crew Rating can be changed here (and in the modifiers tab). Crew Experience will show up only if Ship has Experience is checked. Crew Experience isn't automated except for simple calculation.

[Crew Traits]

These show up only if there are any. Cost of getting one is not automated.

[Ship Members]

These show up only if there are any. Clicking on one will pop up the sheet.

## Combat Tab