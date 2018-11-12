In the original Elona, nearly all of the game's data was hardcoded, like characters, items, races, etc. In Elona foobar, much of this data is externalized to allow mods to access them, add new data, or overwrite them. Here is how such custom data is loaded.

1. In the `data.hcl` of a mod's folder, new datatypes are declared and files to load data from are listed. (Certain data types are built-in and implicitly declared by the engine, like characters, items, and tiles, since it wouldn't be possible to run the game without them.)
2. On startup, the files with data declarations are all parsed and loaded into a nested Lua table. Data is organized by `root[datatype_mod_name][datatype_name][declaring_mod_name][id]`, namespaced first by the mod the type of data was declared in (which is `core` for built-in types), then the mod the data instance was declared in. At this point, data could be edited programatically by modders.
3. For built-in data types, the data is loaded from Lua into native code for compatibility. Otherwise, the data is usually accessed from Lua directly.

There are a few exceptions to this mechanism.
- `locale` files are loaded separately depending on the language chosen.
- `config_def` files are parsed and loaded upon accessing the options menu.

In the future, built-in types like character data could be loaded lazily from Lua memory to prevent complete duplication of data between C++ and Lua.