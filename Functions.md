## Tools:makeObject(tag, image, XY, makeGraphic)

!!This is a self function!! 

This is addLuaSprite() combined with makeGraphic() but it can be used for both Graphic making and images

### string:tag
This is what your sprite will be called by in lua and haxe  
You can only have one of a tag so make sure you don't have many of the same tags
### string:image
This string is tied together with the `Directory` var which is used to not type the path  
The image needs to be a PNG 
### table:XY
This is a lua table that is used to define both the X and Y values  
[1] = X:float    
[2] = Y:float   
### table:makeGraphic
This is a lua table that is used to define the makeGraphic() args   
[1] = width:float   
[2] = height:float   
[3] = color:string   
> EX: {750, 320, "277d52"}    

***

## Tools:makeObjectAnim(self, tag, image, XY, spriteType)

!!This is a self function!! 

This is addAnimatedLuaSprite() but with the auto table thing

### string:tag
This is what your sprite will be called by in lua and haxe  
You can only have one of a tag so make sure you don't have many of the same tags   
### string:image
This string is tied together with the `Directory` var which is used to not type the path  
The image needs to be a PNG and there needs to be a XML with the same name 
### table:XY
This is a lua table that is used to define both the X and Y values  
[1] = X:float    
[2] = Y:float   
### string:spriteType
This is not really needed most of the time so you can just leave it out alot of the time
but if your sprite is a texture atlas put the words "tex" there

***

## Tools.setObjectParams(tag, scaleXY, scrollFactorXY, flipX, objectOrder, setCamera)

Note: all of these values can be set to nil and it will still work 

### string:tag  
The object you want to set the following values off 
### table:scaleXY
This sets the tag.scale X and Y via a table  
[1] = X:float   
[2] = Y:float   
### table:scrollFactorXY    
This sets both of the setScrollFactor() args  
[1] = X:float   
[2] = Y:float   
### boolean:flipX
flips the sprite if true 
### number:objectOrder
sets the object order of the tag 
### string:setCamera
sets the camera to the string
there 3 cameras 
`game, hud, other`

***

