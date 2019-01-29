# Loading and storing assets

Assets means all resources for game playing, especially audio and graphics:

- Sound
- Music
- Map
- Scene
- Character chip
- Item chip
- Map chip
- PCC
- Portrait
- UI parts
- Other images
- etc

## Lazy loading

They are basically loaded **on demand** (lazy loading), i.e., do not loaded until each is actually needed. First, `Elona foobar` traverses all (enabled) mods, creating "data tables". There are some predefined data tables -- the above data types are predefined -- under `src/elona/data/types` directory. The tables have data's IDs and linked filenames at least. Then, when the actual resource is needed (play, draw, and so on), it is loaded.

## Eager loading

There are, however, some exceptions. Part of resources are "pre-loaded" before `Elona foobar` shows the main title menu, in other words, during the loading screen is displayed (eager loading). The targets of pre-loading are as follows:

- Some sound effects which most frequently used
  - Example: kill, attack
- (*) All character chips
- (*) All item chips
- (*) All PCCs
- (*) All portraits
- All UI parts

Note: for assets marked as `(*)`, we should consider a good solution to avoid boosting startup time.


## Assets GC

Both vanilla's and the current foobar's implementation release each asset after using. I think it is waste and should be optimized by introducing a simple garbage collection (assets GC). We do not need so complicated method. All we need is, at least I expect, to store all (or almost all) resources in memory until sweeping. Elona has some points suitable for GC's sweeping, such as map changing and sleeping.
