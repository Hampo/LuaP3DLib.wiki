This is the most common use case for the library, and the main reason it was built.

All the tutorials on this page assume that your mod has the library loaded, as explained in [Getting Started](https://github.com/Hampo/LuaP3DLib/wiki/Getting-Started#configuring-an-external-lua-environment).

# Adding a chunk to an existing file
A big reason for the library is to help reduce mod size. If you want to add a change a couple of chunks to a `L1_TERRA.p3d`, you don't need to include a 1.32MB file, where 99% of it is the base game's file.

## 1) Configuring the Path Handler
If you don't already have one, create a file called `CustomFiles.ini` in the root of your mod's folder. This file contains all the path handling for files that [Custom Files](https://docs.donutteam.com/docs/lucasmodlauncher/hacks/cf/intro) handles.

In the `PathHandlers` header, create a handler for `L1_TERRA`.

```ini
[PathHandlers]
art\\L1_TERRA.p3d=Resources/HandleL1Terra.lua
```

## 2) Writing the Path Handler
Create a file in your `Resources` folder, with the same name as you put in `CustomFiles.ini`.

This file will be called every time `L1_TERRA` is loaded. What we need to do is load the file, modify it, then `Output` it back to the game.

```lua
-- Get the path - we know this is L1_TERRA, but it's good practice to make a path handler dynamically get the path
local Path = GetPath()

-- Print to console that we're starting the path handler for this file
print("LuaP3DLib path handler started", Path)

-- To read a game file, we need to get the path in the virtual file system. See the docs for more details: https://docs.donutteam.com/docs/lucasmodlauncher/hacks/cf/virtual-file-system
local GamePath = "/GameData/" .. Path

-- Create the P3DFile
local P3DFile = P3D.P3DFile(GamePath)

-- Create the Locator chunk - We'll using a type 14 to create a coin, and we'll place it at 0,0,0
local Locator = P3D.LocatorP3DChunk("Custom Coin", P3D.Vector3(0, 0, 0), 14)

-- Add the locator to the P3DFile
P3DFile:AddChunk(Locator)

-- Output the P3DFile to the game
P3DFile:Output()
```

# Modifying an existing chunk
Similar to adding a chunk, including an entire Pure3D file to modify a single chunk makes your mod needlessly large.

Doing it dynamically _also_ allows for Pure3D edits based on mod settings.

For this example, we'll allow the end user to dynamically choose a colour for the radar.

## 1) Creating the mod setting
As we're allowing the end user to pick the colour, we need to add a mod setting. This is done by adding a `[Setting]` block to the `Meta.ini`.

To add a colour setting, you can append the below to the end of `Meta.ini`.

```ini
[Setting]
Name=RadarColour
Type=Colour
Title=Radar Colour
Default=0xFF00FF00
Alpha=0