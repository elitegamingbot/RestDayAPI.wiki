# Constructor
[Match(x,y,w,h)](#matchxywh)

# Methods/Functions  
[setX(x)](#setxx)  
[setY(y)](#setyy)  
[setW(w)](#setww)  
[setH(h)](#sethh)  
[getX()](#getx)  
[getY()](#gety)  
[getW()](#getw)  
[getH()](#geth)  
[toRegion()](#toregion)  

### `Match(x,y,w,h)`  
   Description:  
   Use for initializing a match object. Match is usually a return by bot:getLastMatch() function
  
   Parameter:  
   `x` - x coordinate of the screen  
   `y` - y coordinate of the screen  
   `w` - width of the match  
   `h` - height of the match
     
   Example Usage:  
   ```
   match=nil
   bot=Bot()
   if bot:imageExists("image.png","[Bot]",true) do
    match=bot:getLastMatch()
   end
   if match~=nil do
    bot:click(match)
   end
   ```
### `setX(x)`  
   Description:  
   set the x field of the match object
  
   Parameter:  
   `x` - x coordinate of the screen  
     
   Example Usage:  
   ```
   region=Region(25,15,125,125)
   bot=Bot()
   match=nil
   if bot:imageExists(region,"test.png","[Bot]",true)
      match=bot:getLastMatch()
   end
   if match~=nil do
      match:setX(match:getX()+25) --add 25 to x
      bot:click(match)
   end
   ```
### `setY(y)`  
   Description:  
   set the y field of the match object
  
   Parameter:  
   `y` - y coordinate of the screen  
     
   Example Usage:  
   ```
   region=Region(25,15,125,125)
   bot=Bot()
   match=nil
   if bot:imageExists(region,"test.png","[Bot]",true)
      match=bot:getLastMatch()
   end
   if match~=nil do
      match:setY(match:getY()+31) --add 31 to y
      bot:click(match)
   end
   ```
### `setW(w)`  
   Description:  
   set the w field of the match object
  
   Parameter:  
   `w` - width of the match object
     
   Example Usage:  
   ```
   match=Match(25,25,133,132)
   bot=Bot()
   match:setW(144) -- 25,25,144,132
   bot:click(match) -- click at 25,25
   ```
### `setH(h)`  
   Description:  
   set the h field of the match object
  
   Parameter:  
   `h` - height of the match object
     
   Example Usage:  
   ```
   match=Match(25,25,133,132)
   bot=Bot()
   match:setH(144) -- 25,25,133,144
   bot:click(match) -- click at 25,25
   ```
### `getX()`  
   Description:  
   return the x field of the match object
  
   Return:  
   `number` - x coordinate of the screen  
     
   Example Usage:  
   ```
   match=Match(25,25,124,124)
   bot=Bot()
   print(match:getX()) -- prints 25
   ```
### `getY()`  
   Description:  
   return the y field of the match object
  
   Return:  
   `number` - y coordinate of the screen  
     
   Example Usage:  
   ```
   match=Match(25,50,124,124)
   bot=Bot()
   print(match:getY()) -- prints 50
   ```
### `getW()`  
   Description:  
   return the w field of the match object
  
   Return:  
   `number` - width of the match object 
     
   Example Usage:  
   ```
   match=Match(25,50,133,525)
   bot=Bot()
   print(match:getW()) -- prints 133
   ```
### `getH()`  
   Description:  
   return the h field of the match object
  
   Return:  
   `number` - height of the match object 
     
   Example Usage:  
   ```
   match=Match(25,50,151,120)
   bot=Bot()
   print(match:getH()) -- prints 120
   ```
### `toRegion()`  
   Description:  
   returns new `Region` object
  
   Return:  
   `Region` - a region object
     
   Example Usage:  
   ```
   match=Match(25,50,151,120)
   bot=Bot()
   if bot:imageExists(match:toRegion(),"abcde.png","[Bot]",true) do
    bot:clickLastMatch()
   end
   ```