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
[_Source_](/copybugpaste/HomebrewAPI/blob/master/Examples/GadgetTemplate.lua)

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
function main(gameObject)
  AwesomeMod.gameObject = gameObject
  return AwesomeMod
end
```
^ this. You should put your mod name instead of "AwesomeMod", but this line is important to have on pretty much any HB mod.

The ``function main`` bit is specific to _gadgets_, you won't need it in "normal" mods.

```lua
AwesomeMod:Awake()
```
is automatically called whenever

* The Player selects this gadget (If in GadgetLua)
* /reloadlua is called (If in ModLua)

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
_[Source](/copybugpaste/HomebrewAPI/blob/master/Examples/Flashlight.lua)_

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
self.lightComponent.type = LightType.Spot --defaults to Point light so, change to spot
self.lightComponent.range = 1000 --up the range a fair bit
self.lightComponent.intensity = 1.5 --up the intensity a bit
self.lightComponent.spotAngle = 55 --set the angle to a neat 55°
```
so pretty much everything that's available in Unity C# too, just a bit weird of a syntax.

### Let's start coding then
First of all, we need the default mod definition, as always.
```lua
local Flashlight = {}
```

Then some Gadget setup code, this is HB-specific:
```lua
function main(gameObject)
  Flashlight.gameObject = gameObject
  return Flashlight
end
```

Now, the Awake() function:
```lua
function Flashlight:Awake()
  self.useKey = HBU.GetKey("UseGadget") -- check out  HB > Settings > Input
  
  self.lightObject = GameObject("Flashlight")
  
  self.lightObject.transform:SetParent(Camera.main.transform)
  self.lightObject.transform.localPosition = Vector3(0,0,0)
  self.lightObject.transform.localRotation = Quaternion.identity
  
  self.lightComponent:AddComponent("UnityEngine.Light")
  
  self.lightComponent.type = LightType.Spot -- default is a point light, so change to spot
  self.lightComponent.range = 1000 -- up the range a fair bit
  self.lightComponent.intensity = 1.5 -- up the intensity a bit
  self.lightComponent.spotAngle = 55 -- set the angle to a neat 55°
  self.lightComponent.enabled = false -- turn it off by default
end
```
this code sets up ``self.useKey``, which is used for toggling the Light. Also it sets ``self.lightObject`` to be a GameObject named "Flashlight", sets the parent to ``Camera.main.transform`` so it's always where the Player is. Next up we set the localPosition to zero, so it isn't offset from the main Camera, then ``localRotation = Quaternion.identity`` is pretty much the same, but for rotation, meaning the flashlight is always pointing forwards.

The next bit adds a Light Component as described above and sets some parameters to make it more Flashlight-ish.

Next up is the Update function:
```lua
function Flashlight:Update()
  if(self.useKey:GetKeyDown())then
    self.lightComponent.enabled = not self.light.enabled
  end
end
```
the Update function simply checks if the key is _down_ **this very frame**. Meaning if you start pushing the button _like, right now_, ``self.lightComponent.enabled`` would toggle. Meaning that you can now switch your Flashlight on and off!

The OnDestroy function is called when the script gets reloaded, HB closes or you switch to another gadget:
```lua
function Flashlight:OnDestroy()
  GameObject.Destroy(self.lightObject)
end
```
we should destroy ``self.obj``, since it re-spawns next time we could need it. If we would not use this function, we would get a new light every time the player uses the Flashlight gadget.


Well here it is, the full script:
```lua
local Flashlight={}
function main(gameObject)
  Flashlight.gameObject = gameObject
  return Flashlight
end

function Flashlight:Awake()
  self.useKey = HBU.GetKey("UseGadget") -- check out  HB > Settings > Input
  
  self.lightObject = GameObject("Flashlight")
  
  self.lightObject.transform:SetParent(Camera.main.transform)
  self.lightObject.transform.localPosition = Vector3(0,0,0)
  self.lightObject.transform.localRotation = Quaternion.identity
  
  self.lightComponent:AddComponent("UnityEngine.Light")
  
  self.lightComponent.type = LightType.Spot -- default is a point light, so change to spot
  self.lightComponent.range = 1000 -- up the range a fair bit
  self.lightComponent.intensity = 1.5 -- up the intensity a bit
  self.lightComponent.spotAngle = 55 -- set the angle to a neat 55°
  self.lightComponent.enabled = false -- turn it off by default
end

function Flashlight:Update()
  if(self.useKey:GetKeyDown())then
    self.lightComponent.enabled = not self.light.enabled
  end
end

function Flashlight:OnDestroy()
  GameObject.Destroy(self.lightObject)
end
```

All you need to do is have this into the Gadget Folder, as ``Flashlight.lua`` along with ``Flashlight.info`` and ``Flashlight.png``. Here is an example for ``Flashlight.info``:

```RIGHT MOUSE > TOGGLE LIGHT```

yes that's it. It should be nothing more than a short info for your Gadget's keys.

``Flashlight.png`` should be the Preview Image that's shown on the bottom. Something like:

![Flashlight.png](https://github.com/Ryz3D/hbWiki/raw/master/Flashlight.png)

(I made this, I'm so Bob Ross!)

All that's left now is typing /reloadlua in HB and _bam_, you've got yourself a sweet little Flashlight and hopefully learned quite a bit 😄.

Thanks for reading :)