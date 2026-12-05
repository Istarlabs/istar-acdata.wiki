# Running under Linux

The games run in Proton. Windows programs share memory through named file mappings (`Local\acpmf_physics` and the
others), which Wine keeps inside the game's prefix: a Linux program cannot see them.

[simshmbridge](https://github.com/spacefreak18/simshmbridge) closes the gap with two programs:

1. **`acshm`**, a Linux program, creates `/dev/shm/acpmf_physics`, `acpmf_graphics` and `acpmf_static`, 2048 bytes
   each. Start it **before** the game.
2. **`acbridge.exe`** runs inside the game's prefix, with **the same Proton the game uses**, and maps the Windows names
   onto those files. In Steam's launch options:

   ```
   %command% & sleep 5 && "<path to the Proton>/proton" run "<path to>/acbridge.exe"
   ```

   With a different Proton, Steam starts a second Wine server for the bridge, and the game stays on its loading
   screen.

The library does not care where the bytes come from: it parses a `QByteArrayView` of a page. Mapping the files,
polling them and deciding when the game is gone stays in the application.

## Recording a session

`Scripts/capture.py` in the repository records the three pages (and the broadcasting API, if asked) into a file and
prints what it reads, so a layout question can be settled against the game. It finds the Proton a game is set to in
Steam's `config.vdf`. A recording holds the player's profile name from the static page: keep it out of anything
public.
