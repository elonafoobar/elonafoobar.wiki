# Description
Having game data be easily modifiable and extendable by mods will allow a lot of expressiveness with the kinds of things that can be added to `Elona_foobar`. It will also be necessary in order to implement features from other variants, such that `foobar` can become the "one true variant". Accomplishing such a thing will be ridiculously hard, given the amount of user code that could be written and the need for it all to not make the base game act badly, but hopefully this page will bring to light some of the difficulties of doing so.

## Potential scenarios
Here are a few scenarios where having such a system for managing data becomes important.

- Adding new characters, items, maps, and more.
- Adding a defined set of special actions that the AI can use to character instances which have an evolution ID set in the instance's mod variables, regardless of which mod added the characters or evolution data.
- Changing the spawn rarity of all characters with a given race, or all items in a given subcategory, regardless of where they were defined.
- Adding a list of locations for a specific map where an auto-travel feature can move the player. The auto-travel feature shouldn't care which mod the locations came from, only that locations might or might not have been added for the current map.
- Modifying the number/effects of choices in random event dialogs, or adding new random events.
- Modifying preexisting character dialogs to add new choices.
- `omake` has a title system, where by satisfying certain conditions, a title will be unlocked, the activating of which causes changes in game behavior. This could be implemented with data entries of a `title` type in the `omake` mod. However, other mods may want to add their own titles without changing the mod for `omake`.

Some of this should be possible just by writing definition files, and all of it should be possible using a programmatic interface to the entire data repository for more advanced modding.

## Potential issues
Here are some issues which may arise and some potential solutions.
- Data has to be identified somehow. If data identifiers can conflict globally, then two completely unrelated mods could become unusable together simply because of a name collision.
  + Make data namespaced both by the mod that declares its type and the mod that declares the instance. That way the only possible name collisions between data types and data instances is within the same mod. (There is a universal requirement that all mod identifiers are unique.)
- There should be an expectation that all data of a certain type should have a defined set of fields, and only the ones marked as optional can be potentially `nil`.
  + Define a simple declaration format for required and optional fields, which also provides the type of each field.
- If a mod references a file inside a data instance, like a character sprite, the loading system either has to know what mod the file originates from, or allow mods to access any other mod's data (which is bad).
  + Keep track of the originating mod when loading the definition file and through the `__index` metafunction in Lua. (The mod's name will always be an immutable global member of the Lua environment, to tell what mod is running the script.)
- The system has to interface with the existing data structures in C++.
  + As more data is externalized, this will hopefully become less of a problem.
- Certain data has to be loaded by the time the title screen is shown, like races and classes for the character creation screen.
  + This will fix in place the order of initialization for things like configuration and programmatic data editing.
- Good documentation is needed for user-defined data types so modders understand how changing them will affect things.
  + Add automatically generated documentation though Doxygen-like syntax. One benefit of HCL over JSON is the ability to use comments.
- Mod updates can make savefiles incompatible between versions.
  + Add a migration system, or in the worst case remove the incompatible entities/send the player to a known good map.
- It has to not crash the game and be reasonably fast.
  + Try not to implement it in a manner that is too complex. It's mostly a problem of getting data into memory, transforming it through scripts, and verifying it's of the correct format.
  + If parsing becomes a bottleneck, a loading screen may have to be added.

## Requirements
This isn't a complete list and is entirely open to change, but hopefully it will cover enough to allow the level of flexibility needed while avoiding some pitfalls.

### Definition
- Data identifiers/fields should be alphanumeric lowercase only, with no other symbols except underscores (`_`).
- Data identifiers/fields prefixed with an underscore are reserved and should not be addable to new data types.
- Data types should have predefined fields, and no other fields should be able to be added by other mods.
  + There can also be optional fields. Fields that are not optional should give errors if missing.
  + All fields should give errors if they are of the wrong type by the time the data editing stage finishes.
  + Fields declared as an identifier to another datatype could be resolved to point to the definition table in the registry for that identifier. This can also act as validation in case the identifier is not found in the registry.
    - Circular references would have to be detected somehow. It may be possible to allow them in certain circumstances, depending on Lua table rules.
  + Fields declared as `export` could be resolved to point to the function reference in the `Exports` table they correspond to.
    - It should be safe as the `Exports` table will be immutable once all mods are loaded.
    - This resolution may have to happen multiple times if there are multiple data loading stages, like for title screen and savefile load.
- Importantly, it should be possible to add new instances of data types and extensions that mods declare in completely separate mods. This will allow "mods for creating mods" to be creatable, potentially removing the need for any scripting in some instances.

### Programmatic interface
- There should be a data loading stage where data in the registry's Lua table can be modified. This would be similar to Factorio's data loading stage, where an isolated Lua environment is created and API access is limited.
- It should be possible to keep track of which mods modify what data during the data modifying stage. For example, this would be important for determining what relative directory to use when changing the path of an asset, because the assumption is the mod which declares the path has the mod root directory to use. If a mod programmatically changes the path, it would need to be updated internally (through a metatable or otherwise) to append the correct absolute mod path for the mod which changed it.
- Setting a data field that is of the wrong type should generate a warning or error.
- It should be possible to programmatically remove data. (However, this may be error-prone for characters/items created in native code that expect a certain ID to be available)
- It should be possible to programmatically generate data based on a seed.
  + For seed-based data to work, the seed would have to be loaded from a selected savefile before mod data is edited. In this case there might have to be another data editing stage just for creating such procedural data. One reason is that the list of races/classes has to be loaded by the time the title screen is reached.
- After the data editing stage, all data should become immutable.
  + If it weren't, it would cause the data structures natively loaded to become out of date if the definitions were dynamically modified. This could be mitigated by removing the extra data structure layer in C++, or using a caching/transaction mechanism to update data when the main game loop is running. Either solution would save memory from duplicated definitions in both Lua and C++.

### Extending existing data
- There should be an extension system for existing data types, allowing new fields to be added in a nondestructive way. For example, a data type could be declared to extend an existing one. This means it will be indexed by the ID of instances of the extended type. When data is resolved, it should be possible to access the extensions when accessing instances of the data type that was extended.
  + This could be a common use case for data that is added for only certain instances of the extended type. One example would be character evolution data, which is tied to specific character IDs. An extension could declare a single evolution per character for a set of characters. But if a character referenced by an extension is not found in the registry, no errors should occur. This would allow feature support for mods that can be loaded optionally depending on if an optional mod is loaded or not.
- The extensions are namespaced by mod like regular data types, so name collisions are only possible within the scope of the defining mod.
- Extension data should be resolved at some point in time so the extended data instances can access the extensions through the field `_ext`. It is indexed in the same manner as the registry, by datatype ID then data instance ID.
  + Because there may be multiple data loading stages depending on whether or not a savefile is loaded, it may need to be resolved multiple times.
- Multiple extension instances of a certain type could be allowed per parent data instance.
  + Even for some cases where one instance only makes sense, some extensions can use multiple.
  + Even if one extension per data definition is used, the individual extension IDs can't conflict if extension data is implemented in the same way that regular data is.
- Semantically, all extension should do is allow indexing one data type by a different data type's ID.

### Compatibility
- There should be some kind of a migration system if the data definitions change somehow between published mod versions. 
  + The migration code would have to be run once globally and each time a map is loaded, for the global and map-local `Store` tables.
- There has to be a way to handle data IDs in existing savefiles which are missing in the registry (due to mods not being loaded). If entities cannot be loaded, in the worst case the save should be backed up automatically and the missing entities should be removed from the world.
  + The case that the player saved the game in an unknown map may need to be handled also. However, there is likely enough data in `mdata.s1` and `map.s1` to at least allow the game to be loadable before the player is moved elsewhere.
- A savefile's header should declare what mods were used at the time of saving and their versions, so data can be loaded properly.
  + It would probably be difficult to support removing an existing mod from a savefile in a universal manner.

## Example
Here is a complete, hypothetical example of what the data extension system might ideally look like.

### Data declaration
First, mods declare data that can be extended by other mods in some file like `defines.hcl`. The base game could also define some implicit data types that the game requires to function, like characters.
```hcl
define_data map {      # creates "core.map", as the current mod is "core"
    name = string
    generator = export # exported Lua function

    optional {
        prevents_teleport = boolean
    }
}
```

Then, data is placed into definition files. In this example, `initializer` would reference a Lua function loaded by this mod (`core`) to initialize the level when first visiting it, or if the regeneration date has passed. (The map format hasn't been set in stone yet.)
```hcl
map vernis { # creates "core.vernis"
    name = "core.locale.map.vernis.name"
    initializer = "exports:core.mapgen.vernis"
}

```

Then a file named `data.hcl` is created to declare which files to load and their corresponding types. The fully qualified type name is required since the definitions use only the data type name. This could be changed in the future to simplify things.

```hcl
data {
    defines = "defines.hcl"

    load {
        core.chara = ["data/chara.hcl"]
        core.item  = ["data/item.hcl"]
        core.map   = ["data/map.hcl"]
    }
}
```

Now the type `core.map` is accessible by other mods for extension. Someone could create a new mod and add a new map to the list of available maps.

```hcl
# in mod "asseria"

map vindale {
    name = "asseria.locale.map.vindale.name"
    initializer = "exports:asseria.mapgen.vindale"
    prevents_teleport = true
}
```

Then `asseria.vindale` would be available for traveling to. Of course, the infrastructure for linking maps together has to be built also, but that's another problem entirely.

### Extending data definitions
Beyond adding new maps, it could be possible to change the behavior of all maps for which certain data exists, through the extension system. One example would be events that are triggerable by walking over a certain map tile. The map events mod doesn't need to create this data itself; instead other mods that use it as a dependency could add new events without the original mod having knowledge of them.

```hcl
# in mod "map_events"

define_extension map_event { # creates "map_events.map_event"
    _id = core.map           # required by define_extension
    position = position
    callback = export 
}
```

Then, some other mod could create new map events.

```hcl
# in mod "add_map_events"

map_event vernis1 {
    _id = "core.vernis"
    position = { x = 10, y = 20 }
    callback = "exports:add_map_events.vernis1"
}

map_event vernis2 {
    _id = "core.vernis"
    position = { x = 20, y = 10 }
    callback = "exports:add_map_events.vernis2"
}
```

The idea is the extension data `add_map_events.vernis1` and `add_map_events.vernis2` will be automatically joined to the definition of `core.vernis` in a separate, reserved table. This will allow quicker lookup of all extension data for a definition.

If the parent data being referenced is not found at some point, the extension could be discarded. This is to support mods with optional support for other mods if they're also loaded.

### Retrieval and usage of data
Finally, the `map_events` mod implements the event handling through an event hook, run after the player has finished moving. If the map has any events and the player is standing on an untriggered event, this hook will run the function the event references.

```lua
local function handle_events()
   local map_id = Map.id() -- core.vernis
   local map_def = Registry.get("core.map", map_id)
   
   -- Get extension data for map_events.
   -- The extension table is automatically resolved onto the extended
   -- data instance. It prevents having to iterate all map_event
   -- instances to look for the _id field matching the map's ID.
   local events_for_map = map_def._ext["map_events.map_event"]
   
   -- If extension data in map_events.map_event was defined for this
   -- map, check the events it provides.
   if events_for_map then
       for id, event in pairs(events_for_map) do
           print(id) -- add_map_events.vernis1, ...
           if not Store.map_local.events_finished[id] and Chara.player().position == event.position then
               -- exports are also automatically resolved onto the
               -- data instance from their identifiers
               event.callback()
               Store.map_local.events_finished[id] = true
           end
       end
   end
end

Event.register("core.all_turns_finished", handle_events)
```

Of course, this is a simple example with no support for multi-tile or recurring map events, but it gives an idea of what the system should be capable of handling.

### Data editing
At some point in the initialization process, data could be edited using Lua. Suppose there is a mod that changes the types of allies you can receive as a first pet. Using the data editing stage, it could be possible to add another entry to the specific dialog for the pet's reunion.

The dialog might be defined like this.

```hcl
define_data popup_dialog {
    image = file
    message = localized_string
    choices = list
}
```

Some popup dialogs could return values to be used by the caller. The definition of the pet dialog might look like this.

```hcl
popup_dialog reunion_with_pet {
    image = "graphic/bg_re13.bmp"
    message = "core.locale.popup.reunion_with_pet.message"
    choices = [
        { text = "core.locale.popup.reunion_with_pet.choices._1", value = "core.dog" },
        # ... 
    ]
}
```

In this example, the return value used is the ID of the character that joins as an ally. Some data fields could be set to use an `any` type or a dynamic one like `table` or `list` instead of requiring a specific one like `string` or `integer`. In this case it allows `popup_dialog` to return any type of value, increasing its generality. (Since popup dialogs could be potentially multipurpose, having documentation of the expected behavior for each one is important.)

When the data editing stage begins, adding a new entry to the dialog might look like this.

```lua
local reunion_with_pet = Registry["core.popup_dialog"]["core.reunion_with_pet"]
local choice = { text = "first_pet.locale.pets.gangster", value = "core.gangster" }

table.insert(reunion_with_pet.choices, choice)
```

Or, this mod could even create a new data type to allow other mods to add their own pets. This would be a pretty ridiculous feature at this point, but it would demonstrate the flexibility of the system to be able to accommodate such a specific feature in the first place.

```hcl
define_data pet {
    text = localized_string
    chara_id = core.chara # requires a string ID that references an existing instance of "core.chara"
}
```

```hcl
pet gangster {
    text = "first_pet.locale.pets.gangster"
    chara_id = "core.gangster"
}

pet silver_wolf {
    text = "first_pet.locale.pets.wolf"
    chara_id = "core.silver_wolf"
}
```

```lua
local reunion_with_pet = Registry["core.popup_dialog"]["core.reunion_with_pet"]
local pets = Registry["first_pet.pet"]

for _, pet in pairs(pets) do
   local choice = { text = pet.text, value = pet.chara_id }
   table.insert(reunion_with_pet.choices, choice)
end
```

Finally, in a mod, the dialog could be called like this.

```lua
local function reunion_with_pet()
   local pet_id = PopupDialog.show("core.reunion_with_pet")
   if pet_id ~= nil and Registry.exists("core.chara", pet_id) then
      local pet = Chara.create(pet_id)
      pet:recruit_as_ally()
   end
end
```

This function could be set to run when the player enters Vernis as a map entry hook, if a flag for entering Vernis has never been set. Another mod could edit the list of callbacks run when entering Vernis so the pet reunion event never triggers. Or perhaps another mod could iterate through each pet choice and change the returned value to hold more information like a conditional checking function, since the `choices` table of `popup_dialog` can hold anything, and only allow the pet to join if the conditional succeeds.

### Implementation
Of course, most of this is nothing but a future plan. At the time of writing, the `Registry` table exists and is currently used to load some of the core data types like characters, items, sprites, music and sound, but the data editing stage hasn't been implemented yet. Neither has the type declaration aspect, nor most of the `Registry` API. Currently, parsing the definition files is the main performance bottleneck, especially on Android with a load time of around 10 seconds. It also isn't really clear this is a good enough way to approach handling data for `foobar`. But hopefully this at least gives an idea of some of the challenges faced when trying to make the game systems open to modification, to the point where most of the other variants' features can be implemented on top of the base game without the need for any extra native code.