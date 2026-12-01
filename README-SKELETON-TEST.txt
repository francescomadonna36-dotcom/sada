HEXA STUDIOS - Skeleton experimental build
==========================================

This is a test build, not a confirmed working character replacement.

The single EXE contains four modified ROB RUN Addressables bundles and a
preview image. When you press Launch, it backs up the four original bundles
to %LOCALAPPDATA%\hexacfg\skeleton_test_backup, copies the experimental
bundles into the installed game, then starts ROB RUN. The original bundles
are restored when the cheat exits normally. If the launcher closes without
starting the game, it also restores the originals.

If the EXE crashes, run it again and close the launcher without pressing
Launch. This calls the restore function. If restoration fails, restore the
four files from the backup folder or use Steam's file verification.

This build is limited to the currently installed ROB RUN catalog
5da2aa55a9a51d399181ae00bf1e7358 and to this PC's game path:
D:\SteamLibrary\steamapps\common\Rob Run
It refuses to apply the model when the catalog does not match.

In-game: open the menu with Insert, select Skin Changer, then Skeleton.
Choose Default to restore the normal local appearance. Outfit Changer is
inactive while Skeleton is selected. The experimental head choice uses
head_8 (male) or f_head_5 (female); the body choice uses Apex (male) or
Classic Sporty (female). Other players using those source cosmetics may
also appear changed on this PC.

The supplied source FBX has no armature or animation. Each visible bone mesh
was rigidly assigned to a nearby ROB RUN bone and packed into the game's
body/head LODs. This has been checked with two bundle parsers, but not tested
in the game. Hair, accessories, material appearance, animation, and game
file integrity behavior are still unverified.

Build source: build_port.bat. WebView2SDK and skeleton_bundles are required.
