## There are few new commands availiable in xash3d fork:
### ent_create
Create entity with specified classname and key/values

`ent_create <classname> <key> <value> <key> <value> ...`

for example:

`ent_create monster_zombie targetname zomb1`

### ent_fire
Make some actions on entity
ent_fire <pattern> <command> <args>
Availiavle commands:
* Set fields (Only set entity field, does not call any functions):
   * health
   * gravity
   * movetype
   * solid
   * rendermode
   * rendercolor (vector)
   * renderfx
   * renderamt
   * hullmin (vector)
   * hullmax (vector)
* Actions
   * rename: set entity targetname
   * settarget: set entity target (only targetnames)
   * setmodel: set entity model (does not update)
   * set: set key/value by server library
       * See game FGD to get list.
       * command takes two arguments
   * touch: touch entity by current player.
   * use: use entity by current player.
   * movehere: place entity in player fov.
   * drop2floor: place entity to nearest floor surface
   * moveup: move entity to 25 units up
* Flags (Set/clear specified flag bit, arg is bit number):
   * setflag
   * clearflag
   * setspawnflag
   * clearspawnflag

### ent_info
Print information about entity by identificator

`ent_info <identificator>`

### ent_getvars
Set client cvars containing entity information (useful for scripting)

`ent_getvars <identificator>`

These cvars are set:
```
ent_last_name
ent_last_num
ent_last_inst
ent_last_origin
ent_last_class
```

### ent_list
Print short information about antities, filtered by pattern

`ent_list <pattern>`