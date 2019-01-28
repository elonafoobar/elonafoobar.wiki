Note: there are several differences between this document and the current implementation.


# Initialization process

1. Load pre-loaded configuration (`/config.txt`). E.g., screen size, music and soound, language.
1. Initialize `snail`.
1. Load a font. If no font provided, `snail` will use the bundled Japanese font. If the font has been removed by user, try to fallback to the bundled English font. Then, if not found too, raise an error and abort. The loaded font will be used for the language selection menu and the loading screen.
1. If `language` option is unspecified, you need to select language.
    1. List available languages from `/lang` directory. The directory has several language definition files, such as `en.txt` and `jp.txt`. The filename must be the same as language's ID which internally used.
    1. Show language selection menu.
    1. Save the selected language.
1. Load the language definition file.
    1. If no font provided in `/config.txt`, `foobar` checks `default_font` field in the language definition file. If it is defined and different from the current loaded font, unload the current font and load the default font instead.
1. Show "Loading..." screen. The following proccesses are performed asynchronously (or pseudo-asynchronously, i.e., load small parts, update screen, load, update, ... Maybe the first prototype will be implemented by the latter method.)
1. Load `/config.txt` again. This phase loads all of the rest options. The most important option is `mods`, the installed and enabled mod list.
1. Load kernel Lua scripts in `/data/lua`.
1. Load locale resources in `/locale/{the current language}`.
1. Load `core` mod.
1. Traverse `/mods` directory, creating dependency tree. If a mod is not listed in `mods` option, it is just skipped. If the dependency graph cannot be solved with the given enabled mod list, report errors and show a dialog, "Mod 'ex_lomias' is needed by 'ex_larnneire', but disabled. Is it okay to load mod 'ex_lomias'?"
1. Load each mod.
1. Show the main title menu and game starts...



# Limitations

- All mod are NOT unloadable (at least, regarded so). Once a mod is loaded, it remains until `Elona foobar` closes. It implies that you cannot select mods for each save. It is impossible to provide a way to unload arbitary mods without any side-effects both for us and for modders.
    - To be honest, I don't like this limitation at all, but I haven't come up with a neat idea to solve expected problems.


