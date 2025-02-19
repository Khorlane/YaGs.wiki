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
`HitPoints: <Additional hit points in addition to the default determined by Level>`<br/>
`ExpPoints: <Additional experience points in addition to the default determined by Level>`<br/>
`Loot:      <Object name>`<br/>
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
## Rooms
The YaGs game world consists of interconnected rooms navigated by 8 compass directions and up, down.
### Format
`<Room name>`<br/>
`<Short description>`<br/>
`<Multi-line long description>`<br/>
`Attack:    <Attack type>`<br/>
`Level:     <Mob level>`<br/>
`HitPoints: <Additional hit points in addition to the default determined by Level>`<br/>
`ExpPoints: <Additional experience points in addition to the default determined by Level>`<br/>
`Loot:      <Object name>`<br/>