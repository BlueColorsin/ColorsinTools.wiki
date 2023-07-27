## Tools
stores all of the functions and variables 

## Table_SetTo 
this is a table that will contain all of the sprites  
meant to be used with addObjectsByTable()  

## Sprites
this is the default table that contains all of the sprites 

_Example : Table_SetTo / Sprites_ 
```lua
otherSprites = {}

function onCreatePost()
   Tools:makeObject("Newgrounds", "newgrounds_logo", {0, 0}) -- will be on Tools.Sprites
   Tools.setObjectParams("Newgrounds", nil, nil , nil ,nil, "hud") -- This is just an example of how you can just skip over values btw

   Tools.Table_SetTo = otherSprites
   
   Tools:makeObject('Zero pack.png', 'unknownMod', {326, 0}) -- will be on the table otherSprites
   setObjectCamera('Zero pack.png', 'hud')

   Tools.addObjectsByTable(Tools.Sprites, {true})
   Tools.addObjectsByTable(otherSprites, {false})
end
```

## Dir
sort for directory this value is put together with the image arg in both `makeObject()` and `makeAnimObject()`  
lets say that your images for your stage is at the directory `mods/SayGexFULLWEEK/images/stageSprites/SayGex/wow.png`  
you would set your directory too `stageSprites/SayGex/` then boom, no needing to type out the directory every time

## BeatEvents, StepEvents, SectionEvents
These 3 functions are a replacement to needing to do 
```lua
if curStep == 20 then debugPrint("Kys boyfriend") end
```
the way that you actually use these is pretty simple 
```lua
Tools.BeatEvents = {
[20] = function()
   debugPrint("Kys boyfriend")
end,
[30] = function()
   debugPrint("Oh shit he actually killed himself")
end
}
```
Tools.BeatEvents can be switched with Tools.StepEvents or Tools.SectionEvents