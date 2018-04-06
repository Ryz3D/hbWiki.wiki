# Intro
### Okay, first things first. What is this all about?
This is a small Wiki to get you started with modding [Homebrew](http://store.steampowered.com/app/325420)
Having some basic knowledge of C# (especially in combination with Unity) and/or Lua would be helpful.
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
### Modding Basics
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

First important thing is
```lua
local AwesomeMod = {}
```
^ this. You should put your mod name instead of "AwesomeMod", but this line is important to have on pretty much any HB mod.

```lua
AwesomeMod:Awake()
```
is automatically called whenever

  The Player selects this gadget (If in GadgetLua)
  /reloadlua is called (If in ModLua)

so you usually use it to _load_ stuff that _does not change_. For example, the Player object never changes, so if we need to do something with the player, we can do it in "Awake()".


```lua
AwesomeMod:Update()
```
is automatically called _every frame_, so be careful what you put into this function.

```lua
--TODO: Do every-frame stuff right here
```
these are comments by the way, pretty handy if you want to point out something so people can understand your code easily.

### _It's alive_
_[Source](https://github.com/copybugpaste/HomebrewAPI/blob/master/Examples/Flashlight.lua)_

So, this is where the fun starts (hopefully). We are going to make a first, simple mod. Our goal is to make a flashlight that you can turn on and off with the push of a button.

First of all, we need to decide if it's going to be a gadget or a mod. I am going to make it a gadget, because HB automatically does some handy stuff like checking if the player is in the builder, a simple UI...

So let's have a look at Unity Lights first of all:
```cs
UnityEngine.Light
	.type		(LightType)
	.range		(float)
	.intensity	(float)
	.spotAngle	(float)
	.enabled	(boolean)
```
This is not [everything you can change](https://docs.unity3d.com/ScriptReference/Light.html), but only what we need right now.

So how do we get a ``UnityEngine.Light``?

Well, first we need a ``GameObject``, which we can create in lua like
```lua
self.lightObject = GameObject("I am a light.")
```
this is a good time to talk about ``self.`` and ``local``: If you only need something _in the near future_, use ``local`` (``local lightObject = GameObject("I am a light.")``), but if you need to use it in, for example, other functions (like between Awake and Update), you need to use ``self.``

Next up is the "I am a light." thing. This sets the name of the GameObject, so we can do
```lua
GameObject.Find("I am a light.")
```

One important note though, if you have trouble with something, try it in the console step-by-step. When it fails, you might need to use ':' instead of '.' (Example: ``AwesomeMod:Awake()`` instead of ``AwesomeMod.Awake()``), if we used the second one, we would not be able to use ``self``, which we do like and need in this case.

Now GameObject -> Light ?
```lua
self.lightComponent = self.lightObject:AddComponent("UnityEngine.Light")
```
If you worked with Unity before, you should know the "Component" system, this just adds a light source to the object.

Now we have a ``UnityEngine.Light`` so guess what, we can now set
```lua
self.lightComponent.type = LightType.Spot
```

### Let's start coding then
First, the Awake() function:
```lua
function Flashlight:Awake()
  self.lightObject = GameObject("Flashlight")
  
  self.obj.transform:SetParent(Camera.main.transform)
  self.obj.transform.localPosition = Vector3(0,0,0)
  self.obj.transform.localRotation = Quaternion.identity
  
  self.obj:AddComponent("UnityEngine.Light")
end
```