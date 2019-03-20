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
2. Parse command line arguments. The most important one is `--profile`.
3. Load the global configuration (`config.hcl`) and get the default profile. It will be used if `--profile` is not passed to.
4. Set profile-local directories like `save/`.
5. Load pre-loaded configuration (`profile/{current profile}/config.hcl`). E.g., screen size, music and sound, and language. The option of `mods` is significant, which defines enabled mods and versions in the current profile. Note that any config definition files have not been loaded so that validations for these options are hard-coded.
6. Initialize `snail`.
7. Load a font. If no font provided, `snail` attempts to load the bundled Japanese font. If the font does not exist, `snail` tries to fallback to the bundled English font. Then, if not found too, raises an error and aborts. The loaded font will be used  for the language selection menu and the loading screen.
8. If `language` option is unset, you need to select language.
    1. List available languages from `locale/` directory. Each subdirectory must have `meta.hcl` file at least. The file defines meta information about the language. Now, we need `name` and `english_name` fields.
    2. Show language selection menu. `name` and `english_name` fields are displayed. System messages like "Please select your language" are provided in Japanese and English. The reason why we load Japanese font if no font is specified is that the bundled English font does not have Japanese glyphs needed here.
9. Load the language's meta information file (`locale/{current language}/meta.hcl`. It can define `default_font` field, the suitable font for the language. If it is different from the current loaded font, unload the current one and load the specified font.
10. Show loading screen. The following processes are performed asynchronously.
11. Initialize the Lua engine. All of Lua modules are initialized here.
12. Start mod installation stage.
    1. Traverse `mod/` folder and get the list of zip files whose filename matches `/[0-9a-z_]-[0-9]{1,2}\.[0-9]{1,2}\.[0-9]{1,2}\.zip/` (e.g., lomias-1.2.3).
    2. Expand each zip file unless the folder which has the same name already exist.
    3. Copy mods listed in profile-local config file from `mod/` to `profile/{current profile}/mod/` if needed, removing the version identifier from the folder name. If the mod has already existed, remove it first.
14. Load mod manifests. Also calculate the loading order based on the dependency graph, checking version requirements are all satisfied.
15. Load configuration.
16. Load keybindings.
17. Load locale resources.
18. Call `init.lua` for each mod.
