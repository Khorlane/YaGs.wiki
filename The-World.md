# World
The [World](https://github.com/Khorlane/YaGs/tree/master/World) folder contains the following files:<br/>
`Mobiles.txt`<br/>
`Objects.txt`<br/>
`Rooms.txt`<br/>
YaGs accesses these file as needed, by opening the file, searching for a given Mob, Object, or Room, then parsing that entry.
## Mobiles
Contains the [Mobs](https://en.wikipedia.org/wiki/Mob_(video_games)) that inhabit our world.
### Format
`<Mob name>`<br/>
`<Short description>`<br/>
`<Multi-line long description>`<br/>
`Attack:    <Attack type>`<br/>
`Level:     <Mob level>`<br/>
`HitPoints: <Additional hit points - added to the default determined by Level>`<br/>
`ExpPoints: <Additional experience - added to the default determined by Level>`<br/>
`Loot:      <Object name>`<br/>
<br/>
Mob name must be unique and is typically two words that make it relatively easy to distinguish one mob from another mob.
## Objects
Contains the [Objects](https://en.wikipedia.org/wiki/Item_(game_terminology)) that exist in our world.
### Format
`<Object name>`<br/>
`<Short description 1>`<br/>
`<Short description 2>`<br/>
`<Multi-line long description>`<br/>
`Weight:   <The weight of the object>`<br/>
`Cost:     <Cost for buying/selling this object>`<br/>
`Type:     <Object type>`<br/>
`Subtype:  <Object subtype>`<br/>
`Value:    <A value associated with the given object, e.g. for a sword, this is damage it does>`<br/>
<br/>
Object name must be unique and is typically two words that make it relatively easy to distinguish one object from another object.
<br/>
Some examples of object type are Weapon, Armor, Food, Drink. Subtype further defines Type, if needed.
## Rooms
The YaGs game world consists of interconnected rooms navigated by 8 compass directions and up, down.
### Format
`<Room number> <Room name>`<br/>
`<Multi-line description>`<br/>
`Terrain:   <Terrain type>`<br/>
`Flags:     <Room flags>`<br/>
`N     NE    E     SE    S     SW    W     NW    Up    Down`<br/>
`##### ##### ##### ##### ##### ##### ##### ##### ##### #####`<br/>
<br/>
The last two lines are the room exits. To keep the parsing code for exits simple, all exits are set to `#####`, then change `#####` to a valid room number for valid exits.
<br/>
For example, if room 150 is to the North of this room, then change the first `#####` to `00150`.