Note: there are several differences between this document and the current implementation.



# Initialization process

## Elona foobar Launcher

1. Collect profiles from `profile/` folder.
2. Initialize `snail`.
3. Load the bundled English font.
4. Show prifile list.
5. Select profile you want to use.
6. Launch `Elona foobar` with `--profile={the profile you selected}`.



## Elona foobar

1. Initialize logger.
1. Parse command line arguments. The most important one is `--profile` to specify the profile.
1. If `--profile` option is not passed to the program or the profile is invalid or cannot be found, load `profile` option from the global configuration file (`config.json`). If the option is not set or the profile is invalid or cannot be found, use `default` as the default profile. If the profile `default` does not exist, create it first.
1. Set profile-local directories.
1. Load preinit options from the profile-local configuration file (`profile/<current profile>/config.json`), e.g., screen size. As any config schema files have not been loaded yet, validations against them have to be hard-coded.
    - Some fundamental GUI settings to show the loading screen.
    - Some of network-related settings. They are referenced when foobar downloads mods.
1. Initialize the graphics library, `snail`.
1. Load the bundled Japanese or English font. If both are removed by the user, try to fallback some font in `font/` folder. If there is no available font, the program aborts.
1. Show loading screen. The following initialization processes are performed concurrently.
1. Initialize the global Lua state.
1. Export some of C++ native APIs to the Lua state.
1. Load the enabled mod list from `profile/<current profile>/mod.json`.
1. Perform *sync-index* operation. Now, we have *the mod index*, a complete list of the available mods and their dependency information.
1. Load the lock file (`profile/<current profile>/_lock.json`).
1. Resolve mod dependencies with the existing information, `base.mod.mods` settings, the mod index, and the lock file.
1. Update or install mods if needed.
1. Scan meta information of the all mods (`<mod folder>/mod.json`).
1. Load configuration schemas (`<mod folder>/config_schema.lua`).
1. Load all the rest configuration from the profile-local configuration file.
1. Initialize I18N-related (internationalization).
    1. Make the list of the available languages. Some mods may add extra languages.
    1. Check whether `base.language.language` option is valid or not.
    1. If the setting has no value or the language is unavailable, query which language the user will use.
1. Call `init.lua` for each mod.
1. Call `data.lua` for each mod.
