# Constructor
[Region(x,y)](#locationxy)

# Methods/Functions  
[setX(x)](#setxx)  
[setY(y)](#setyy)  
[getX()](#getx)  
[getY()](#gety)  

### `Region(x,y,w,h)`  
   Description:  
   Use for initializing a region object. Region is usually use when comparing an image to a certain region on the screen so that the compare algorithm is isolated to that region and be faster than comparing to the whole screen  
  
   Parameter:  
   `x` - x coordinate of the screen  
   `y` - y coordinate of the screen  
   `w` - width of the region  
   `h` - height of the region
     
   Example Usage:  
   ```
   region=Region(756,859,250,160)
   bot=Bot()
   if bot:imageExists(region,"image.png","[Bot]",true) do
    bot:clickLastMatch()
   end
   ```
### `setX(x)`  
   Description:  
   set the x field of the region object
  
   Parameter:  
   `x` - x coordinate of the screen  
     
   Example Usage:  
   ```
   region=Region(25,25,155,215)
   bot=Bot()
   region:setX(region:getX()+25) -- add 25 to x coordinate
   bot:click(region) -- click at 50,25
   ```
### `setY(y)`  
   Description:  
   set the y field of the region object
  
   Parameter:  
   `y` - y coordinate of the screen  
     
   Example Usage:  
   ```
   region=Region(25,25,133,132)
   bot=Bot()
   region:setY(region:getY()+25) -- add 25 to y coordinate
   bot:click(region) -- click at 25,50
   ```
### `getX()`  
   Description:  
   return the x field of the region object
  
   Return:  
   `number` - x coordinate of the screen  
     
   Example Usage:  
   ```
   region=Region(25,25)
   bot=Bot()
   print(region:getX()) -- prints 25
   ```
### `getY()`  
   Description:  
   return the y field of the region object
  
   Return:  
   `number` - y coordinate of the screen  
     
   Example Usage:  
   ```
   region=Region(25,50)
   bot=Bot()
   print(region:getY()) -- prints 50
   ```