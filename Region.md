# Constructor
[Region(x,y,w,h)](#locationxy)

# Methods/Functions  
[setX(x)](#setxx)  
[setY(y)](#setyy)  
[setW(w)](#setww)  
[setH(h)](#sethh)  
[getX()](#getx)  
[getY()](#gety)  
[getW()](#getw)  
[getH()](#geth)  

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
### `setW(w)`  
   Description:  
   set the w field of the region object
  
   Parameter:  
   `w` - width of the region object
     
   Example Usage:  
   ```
   region=Region(25,25,133,132)
   bot=Bot()
   region:setW(144) -- 25,25,144,132
   bot:click(region) -- click at 25,25
   ```
### `setH(h)`  
   Description:  
   set the h field of the region object
  
   Parameter:  
   `h` - height of the region object
     
   Example Usage:  
   ```
   region=Region(25,25,133,132)
   bot=Bot()
   region:setH(144) -- 25,25,133,144
   bot:click(region) -- click at 25,25
   ```
### `getX()`  
   Description:  
   return the x field of the region object
  
   Return:  
   `number` - x coordinate of the screen  
     
   Example Usage:  
   ```
   region=Region(25,25,124,124)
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
   region=Region(25,50,124,124)
   bot=Bot()
   print(region:getY()) -- prints 50
   ```
### `getW()`  
   Description:  
   return the w field of the region object
  
   Return:  
   `number` - width of the region object 
     
   Example Usage:  
   ```
   region=Region(25,50,133,525)
   bot=Bot()
   print(region:getW()) -- prints 133
   ```
### `getH()`  
   Description:  
   return the h field of the region object
  
   Return:  
   `number` - height of the region object 
     
   Example Usage:  
   ```
   region=Region(25,50,151,120)
   bot=Bot()
   print(region:getH()) -- prints 120
   ```