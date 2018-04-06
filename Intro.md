# Intro
### Okay, first things first. What is this all about?
This is a small Wiki to get you started with modding [Homebrew](http://store.steampowered.com/app/325420)
### What does "modding" mean?
Homebrew (I'm going to just call it "HB" from now on) has a Lua modding system that allows access to most of the default C# Unity and System stuff. This means we can kind of copy-paste some C# code (Lua is written a bit differently though).
# Getting Started
### Using mods
There are two "types" of mods: Gadgets and mods.

Gadgets are visible in the Player's inventory, while mods (confusing name, i know), usually run in the background or open up their own little window (example: BuilderTools).
To actually _use_ those, you have to put them in their correct folder, have a look at

`%APPDATA%/../LocalLow/CopyBugPaste/Homebrew14/Lua/`

you should see two Folders called 'ModLua' and 'GadgetLua', if not, create those.
As you might have imagined, background/windowed mods go into ModLua while Gadgets go into GadgetLua.
### Making mods (aka: the fun part)
_[Source](https://github.com/copybugpaste/HomebrewAPI/blob/master/Examples/Flashlight.lua)_

So, this is where the fun starts (hopefully). We are going to make a first quite simple mod.

First of all, we need a basic template:

~~~~lua
local AwesomeMod = {}

function AwesomeMod:Awake()
  print("AwesomeMod:Awake()") --prints 'AwesomeMod:Awake()' to the console, not very important
  
  --TODO: Do starting stuff here
end

function AwesomeMod:Update()
  --TODO: Do every-frame stuff right here
end

return AwesomeMod
~~~~

Alright, let's go through this step by step.