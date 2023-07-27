## Tools:makeObject(tag, image, XY, makeGraphic)

!!This is a self function!! 

This is addLuaSprite() combined with makeGraphic() but it can be used for both Graphic making and images

### string:tag
This is what your sprite will be called by in lua and haxe  
You can only have one of a tag so make sure you don't have many of the same tags
### string:image
This string is tied together with the `Directory` var which is used to not type the path  
The image needs to be a png
### table:XY
This is a lua table that is used to define both the X and Y values  
[1] = X:float    
[2] = Y:float   
> EX: {200, 500}    
### table:makeGraphic
This is a lua table that is used to define the makeGraphic() args   
[1] = width:float   
[2] = height:float   
[3] = color:string   
> EX: {750, 320, "277d52"}    

***

