# Machine Security Settings
Machines now have a lock-button that has 3 states.
* Green open lock -> public
* yellow half closed lock -> friends
* red closed lock -> private

No matter what setting, only the owner can change the security setting.

### Public
Anybody can access the machine.

### Friends
If FTBUtilities ([link to mod](https://minecraft.curseforge.com/projects/ftb-utilities)) is installed, only friends can access, if FTBU is not installed, all players are considered friendly, therefore friends is equal to public.

### Private
Only the owner of the machine, this is the player who places it, can open the gui.

# Turrets
Turrets use the security setting, to determine if a player should be attacked.
If FTBU is not installed, turrets don't attack players, because all players are considered as friends.

If FTBU is installed:
* Public setting -> Turret does not attack players
* Friends setting or Private setting -> Turrets attack players who are not friends of the owner.