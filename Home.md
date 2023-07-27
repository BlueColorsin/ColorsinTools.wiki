# Welcome to the ColorsinTools wiki!
Where you can learn how these functions works :P  

Note   
**!!This is a self function!! means that you need to use a : instead of a . to use it**   

### Docs  
> [Function: makeObject()](https://github.com/BlueColorsin/ColorsinTools/wiki/Functions#toolsmakeobjecttag-image-xy-makegraphic)  
> [Function: makeAnimObject()](https://github.com/BlueColorsin/ColorsinTools/wiki/Functions#toolsmakeobjectanimself-tag-image-xy-spritetype)    
> [Function: setObjectParams()](https://github.com/BlueColorsin/ColorsinTools/wiki/Functions#toolssetobjectparamstag-scalexy-scrollfactorxy-flipx-objectorder-setcamera)    
> [Function: addObjectsByTable()](https://github.com/BlueColorsin/ColorsinTools/wiki/Functions#toolsaddobjectsbytableinput-ontop)   
> [Function: FlashObj()](https://github.com/BlueColorsin/ColorsinTools/wiki/Functions#toolsflashobjtag-startendval-time-ease)    
***
> [Variable: Tools](https://github.com/BlueColorsin/ColorsinTools/wiki/Variables#tools)   
> [Variable: Table_SetTo](https://github.com/BlueColorsin/ColorsinTools/wiki/Variables#table_setto)   
> [Variable: Sprites](https://github.com/BlueColorsin/ColorsinTools/wiki/Variables#sprites)   
> [Variable: Directory](https://github.com/BlueColorsin/ColorsinTools/wiki/Variables#dir)  

> [Variables: BeatEvents, StepEvents, SectionEvents](https://github.com/BlueColorsin/ColorsinTools/wiki/Variables#beatevents-stepevents-sectionevents)  
### How to get started
```lua
Tools = require "path".."ColorsinTools"
```
this will add the module Tools to your script    
but if you are gonna put this into a mod do something like  
```lua
Tools = require "mods/"..currentModDirectory..'/(PATH TO SCRIPT)/ColorsinTools' -- PUT IN ONCREATEPOST
```
This will prevent the mod from breaking if the user changes the mod folder name