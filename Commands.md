## Flags

| Full name           | Prefixes               | 
| ------------------- | ---------------------- | 
| [pickup][#pickup]   | pick, pic, pck, pi     | 
| drop                | dro, drp, dr           | 
| damage              | dam, dmg, dm, da       | 
| target              | targ, tar, tgt, tg, ta |
| interact            | inter, int, in         | 
| attack              | attac, att, at         |
| bypass              | byp, by, bp            |
| cmd                 | command, cm            |
| chat                | cha, ch                |
| tell                | tel, tl, te            |
| god                 | gd, go                 |
| vanished            | vanish, van, va        |
| see                 | none                   |
| auto                | none                   |
| ping                | none                   |
| notify              | none                   |
| online              | none                   |

### pickup
* Default value: **false** (-pickup)
* Changeable: yes
* Description: Player wants to be able to pick up items. Does not fully work for experience orbs.

### drop
* Default value: **false** (-drop)
* Changeable: yes
* Description: Player wants to be able to drop items.

### damage
* Default value: **false** (-damage)
* Changeable: yes
* Description: Player wants to be able to take damage.

### target
* Default value: **false** (-target)
* Changeable: yes
* Description: Allows mobs to target and attack player.

### interact
* Default value: **false** (-interact)
* Changeable: yes
* Description: Allows interaction with the rest of the world, like changing blocks or entities.

### attack
* Default value: **false** (-attack)
* Changeable: yes
* Description: Allows the player to attack or inflict damage on other players or mobs.

### bypass
* Default value: **false** (-bypass)
* Changeable: yes
* Description: Partially bypasses the interact flag - allows player to interact with certain selected items, like doors, chests etc. The list of blocks is fully configurable. TODO: Add a hyperlink to Configuration page.

### cmd
* Default value: **false** (-cmd)
* Changeable: yes
* Description: Turns on the whitelist/blocklist of commands that's configurable. TODO: Add a hyperlink to Configuration page.

### chat
* Default value: **false** (-chat)
* Changeable: yes
* Description: Allows the player to chat.

### tell
* Default value: **false** (-tell)
* Changeable: yes
* Description: Allows you to use /vantell command to private message players even when you're vanished. 

### god
* Default value: **false** (-god)
* Changeable: yes
* Description: Turns on the God Mode.

### vanished
* Default value: **false** (-vanished)
* Changeable: no
* Description: Informational flag that tells you if you're vanished.

### see
* Default value: **true** (+see)
* Changeable: yes
* Description: Decides if the player can see other vanished players, dependless on the "simplyvanish.see-all" permission.

### auto
* Default value: **true** (+auto)
* Changeable: yes
* Description: Decides if AutoVanish is turned on for the player.

### ping
* Default value: **true** (+ping)
* Changeable: yes
* Description: Periodic reminder of being vanished.

### notify
* Default value: **true** (+notify)
* Changeable: yes
* Description: Notify the player (at all) about their own vanish state changes. If set to false, this will override ping.

### online
* Default value: **false** (-online)
* Changeable: yes
* Description: If set, fake join/leave messages are suppressed and suppression of actual join/leave messages is bypassed.

[#pickup]: https://github.com/shindouj/SimplyVanish/wiki/Commands#pickup