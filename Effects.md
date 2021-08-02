# Effects

## Citizen Create

Example: `npc create with name "Test"`

### Syntax

`effect [(sknpc|npc)] (create|register) (with name|named) %text%`

_**Since 1.0.0**_

## Citizen Remove

Example: `npc remove with id 22`

### Syntax

`[(sknpc|npc)] (remove|destroy) (with id|id) %integer%`

_**Since 1.0.0**_

## Set Citizen's Skin

Example: `npc set skin of citizen with id 22 to "Notch"`

### Syntax

`[(sknpc|npc)] set skin of citizen [with id] %integer% to %string%`

## Spawn Citizen

Example: `npc spawn with id 22 at {_location}"`

### Syntax

`[(sknpc|npc)] spawn (with id|id) %integer% at %location%`

_**Since 1.0.0**_

## Make Animation To Citizen Or Player

Example: `npc make citizen player animate "SIT"`

### Syntax

`[(sknpc|npc)] make citizen %offlineplayer% [(animation|animate)] %string%`

_**Since 1.0.0**_

## Set Fly Mode Of Citizen

Example: `npc set fly mode of citizen with id 22 to true`

### Syntax

`[(sknpc|npc)] set fly mode [of] (npc|citizen) (with id|id) %integer% to %boolean%`

_**Since 1.0.0**_

## Citizen Follow

Example: `npc make citizen with id 22 follow to the player with speed 2 and make aggressive level to true`

### Syntax

`[(sknpc|npc)] make citizen (with id|id) %integer% follow to [the] %entity% [with speed %number%] [and] [make aggressive level] [to] %boolean%`

_**Since 1.0.0**_

## Contiune/Pause Citizen

Example: `npc continue navigation of citizen with id 22`     
Example: `npc pause navigation of citizen with id 22`

### Syntax

`[(sknpc|npc)] (pause|continue) navigation of citizen (with id|id) %integer%`

_**Since 1.0.0**_

## Travel Citizen

Example: `npc make citizen with id 22 travel to the location of player with speed 1`     

### Syntax

`[(sknpc|npc)] make citizen (with id|id) %integer% (go|move|travel) to [the] %location% [with speed %number%]`

_**Since 1.0.0**_






