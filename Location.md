# Constructor
[Location(x,y)](#locationxy)

# Methods/Functions  
[setX(x)](#setxx)  
[setY(y)](#setyy)  
[getX()](#getx)  
[getY()](#gety)  

### `Location(x,y)`  
   Description:  
   Use for initializing a location object.  
  
   Parameter:  
   `x` - x coordinate of the screen  
   `y` - y coordinate of the screen  
     
   Example Usage:  
   ```
   location=Location(25,25)
   bot=Bot()
   bot:click(location) -- click at 25,25
   ```
### `setX(x)`  
   Description:  
   set the x field of the location object
  
   Parameter:  
   `x` - x coordinate of the screen  
     
   Example Usage:  
   ```
   location=Location(25,25)
   bot=Bot()
   location:setX(location:getX()+25) -- add 25 to x coordinate
   bot:click(location) -- click at 50,25
   ```
### `setY(y)`  
   Description:  
   set the y field of the location object
  
   Parameter:  
   `y` - y coordinate of the screen  
     
   Example Usage:  
   ```
   location=Location(25,25)
   bot=Bot()
   location:setY(location:getY()+25) -- add 25 to y coordinate
   bot:click(location) -- click at 25,50
   ```
### `getX()`  
   Description:  
   return the x field of the location object
  
   Return:  
   `number` - x coordinate of the screen  
     
   Example Usage:  
   ```
   location=Location(25,25)
   bot=Bot()
   print(location:getX()) -- prints 25
   ```
### `getY()`  
   Description:  
   return the y field of the location object
  
   Return:  
   `number` - y coordinate of the screen  
     
   Example Usage:  
   ```
   location=Location(25,50)
   bot=Bot()
   print(location:getY()) -- prints 50
   ```