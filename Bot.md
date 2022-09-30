# Constructor
[Bot()](#bot)

# Methods/Functions
[click(location)](#clicklocation)  
[click(region)](#clickregion)  
[click(match)](#clickmatch)  
[click(location,msWait)](#clicklocationmswait)  
[clickLastMatch()](#clicklastmatch)  
[rightClick(location)](#rightclicklocation)  
[rightClick(region)](#rightclickregion)  
[rightClick(match)](#rightclickmatch)  
[rightClick(location,msWait)](#rightclicklocationmswait)  
[rightClickLastMatch()](#rightclicklastmatch)  
[mouseDown(button)](#mousedownbutton)    
[mouseUp(button)](#mouseupbutton)  
[mouseMove(location)](#mousemovelocation)    
[type(letters)](#typeletters)  
[type(letters,msWaitEachLetter)](#typelettersmswaiteachletter)  
[type(keyCode)](#typekeycode)  
[keyDown(keyCode)](#keydownkeycode)  
[keyUp(keyCode)](#keyupkeycode)  
[keyDown(letter)](#keydownletter)  
[keyUp(letter)](#keyupletter)   
[getScreenCenter()](#getscreencenter)  
[sleep()](#sleep)  
[sleep(ms)](#sleepms)  
[imageExists(imageName,currentFunction,isTextLog)](#imageexistsimagenamecurrentfunctionistextlog)  
[imageExists(imageName,currentFunction,isTextLogs,comparePercentage)](#imageexistsimagenamecurrentfunctionistextlogscomparepercentage)  
[imageExists(region,imageName,currentFunction,isTextLog)](#imageexistsregionimagenamecurrentfunctionistextlog)    
[imageExists(region,imageName,currentFunction,isTextLog,comparePercentage)](#imageexistsregionimagenamecurrentfunctionistextlogcomparepercentage)  
[getLastMatch()](#getlastmatch)    
[findAll(region,imageName)](#findallregionimagename)  
[getLastFind(i)](#getlastfindi)  
[setImagePath(path)](#setimagepathpath)  


### `Bot()`  
   Description:  
   Use for initializing a bot object. It is use for controlling your mouse and keyboard and detects images on the screen
     
   Example:  
   ```
   location=Location(25,25)
   bot=Bot()
   bot:click(location)
   ```
### `click(location)`
   Description:  
click left mouse at a given x,y coordinates of the location object  

   Parameter:  
   `location` - a `Location` object
   
   Example Usage:
   ```
   location=Location(50,50)
   bot=Bot()
   bot:click(location)
   ```

### `click(region)`
   Description:  
   click left mouse at a given x,y coordinates of the region object

   Parameter:  
   `region` -a `Region` object
   
   Example Usage:
   ```
   region=Region(250,250,20,20) --x,y,w,h
   bot=Bot()
   bot:click(region)
   ```
 
### `click(match)`
   Description:  
click left mouse at a given x,y coordinates of the match object

   Parameter:  
   `match` - a `Match` object
   
   Example Usage:
   ```
   match=Match(250,250,20,15) --x,y,w,h
   bot=Bot()
   bot:click(match)
   ```
   
### `click(location,msWait)`
 Description:  
click left mouse at a given x,y coordinates of the location object then wait according to the given milliseconds wait

   Parameter:  
   `location` -a `Location` object  
   `msWait` -a number use for waiting after clicking the location e.g. 1000 for 1 second  
  
   Example Usage:
   ```
   location=Location(250,250)
   bot=Bot()
   bot:click(location,2500) -- after clicking waits for 2.5 seconds
   ```
 
### `clickLastMatch()`
  Description:  
  click the last match object created after detecting image on the screen using any imageExists function
  
   Example Usage:
   ```
   bot=Bot()

   --first example
   if bot:imageExists("image.png","[Bot]",true) then
    bot:clickLastMatch()
   end

   --second example
   region=Region(25,25,50,75)
   if bot:imageExists(region."image.png","[Bot]",true) then
     bot:clickLastMatch()
   end
   ```
### `rightClick(location)`
Description:  
  right click at a given x,y coordinates of the location object  
  
   Parameter:  
   `location` - a `Location` object
   
   Example Usage:
   ```
   location=Location(725,875)
   bot=Bot()
   bot:rightClick(location)
   ```
### `rightClick(region)`
Description:  
  right click at a given x,y coordinates of the region object  
  
   Parameter:  
   `region` - a `Region` object
   
   Example Usage:
   ```
   region=Region(255,344,125,65) --x,y,w,h
   bot=Bot()
   bot:rightClick(region)
   ```
### `rightClick(match)`
Description:  
  right click at a given x,y coordinates of the match object  
  
   Parameter:  
   `match` - a `Match` object
   
   Example Usage:
   ```
   match=Match(255,344,125,65) --x,y,w,h
   bot=Bot()
   bot:rightClick(match)
   ```
### `rightClick(location,msWait)`
Description:  
right click at a given x,y coordinates of the location object then wait according to the given milliseconds wait

   Parameter:  
   `location` -a `Location` object  
   `msWait` -a number use for waiting after clicking the location e.g. 1000 for 1 second  
  
   Example Usage:
   ```
   location=Location(250,250)
   bot=Bot()
   bot:rightClick(location,2500) -- after right clicking waits for 2.5 seconds
   ```
### `rightClickLastMatch()`
  Description:  
  right click the last match object created after detecting image on the screen using any imageExists function
  
   Example Usage:
   ```
   bot=Bot()

   --first example
   if bot:imageExists("image.png","[Bot]",true) then
    bot:rightClickLastMatch()
   end

   --second example
   region=Region(25,25,50,75)
   if bot:imageExists(region."image.png","[Bot]",true) then
     bot:rightClickLastMatch()
   end
   ```
### `mouseDown(button)`
Description:  
  press and hold mouse button(left,right or middle)
  
   Parameter:  
   `button` - any of the `Button.LEFT`, `Button.RIGHT`, `Button.MIDDLE`
   
   Example Usage:
   ```
   closeButton=Location(800,900)
   bot=Bot()
   bot:mouseMove(closeButton)
   bot:mouseDown(Button.LEFT)
   sleep(100)
   bot:mouseUp(Button.LEFT)
   ```
### `mouseUp(button)`
Description:  
  release a mouse button(left,right or middle)
  
   Parameter:  
   `button` - any of the `Button.LEFT`, `Button.RIGHT`, `Button.MIDDLE`
   
   Example Usage:
   ```
   closeButton=Location(800,900)
   bot=Bot()
   bot:mouseMove(closeButton)
   bot:mouseDown(Button.LEFT)
   sleep(100)
   bot:mouseUp(Button.LEFT)
   ```
### `mouseMove(location)`
Description:  
  move the mouse to a given x,y coordinates of the location object
  
   Parameter:  
   `location` - a `Location` object
   
   Example Usage:
   ```
   closeButton=Location(800,900)
   bot=Bot()
   bot:mouseMove(closeButton)
   ```
### `type(letters)`
Description:  
  type a keyboard key/s
  
   Parameter:  
   `letters` - the letters you want to type e.g. "I am handsome"
   
   Example Usage:
   ```
   broFr="I am handsome"
   bot=Bot()
   bot:type(broFr)
   ```
### `type(letters,msWaitEachLetter)`
Description:  
  type a keyboard key/s(wait for a given ms each letter)
  
   Parameter:  
   `letters` - the letters you want to type e.g. "I am handsome"
   `msWaitEachLetter` - a number use for waiting for each letters
  
   Example Usage:
   ```
   function slowTyping(textToType)
    local bot=Bot()
    bot:type(textToType,500) --wait for 500ms each letter
   end
   broFr="I am handsome"
   slowTyping(broFr)
   ```
### `type(keyCode)`
Description:  
  type a keycode e.g. Key.VK_W(w key)
  
   Parameter:  
   `keyCode` - any of the Key class virtual key e.g. Key.VK_W  
  
   Example Usage:
   ```
   broFrKeys={Key.VK_I,Key.VK_SPACE,Key.VK_A,Key.VK_M,Key.VK_SPACE,Key.VK_H,Key.VK_A,  
       Key.VK_N,Key.VK_D,Key.VK_S,Key.VK_O,Key.VK_M,Key.VK_E}
   bot=Bot()
   for k,v in ipairs(broFrKeys) do
     bot:type(v)
   end
   ```
### `keyDown(keyCode)`
Description:  
  press and hold the keycode specified. Keycode can be any of the Key class fields e.g. Key.VK_W(w key)
  
   Parameter:  
   `keyCode` - any of the Key class virtual key e.g. Key.VK_CONTROL  
  
   Example Usage:
   ```
   --simulate CONTROL+S key
   bot=Bot()
   --hold CONTROL+S
   bot:keyDown(Key.VK_CONTROL)
   bot:keyDown(Key.VK_S)
   bot:sleep(100)
   --release CONTROL+S
   bot:keyUp(Key.VK_CONTROL)
   bot:keyUp(Key.VK_S)
   ```
### `keyUp(keyCode)`
Description:  
  release the keycode specified. Keycode can be any of the Key class fields e.g. Key.VK_W(w key)
  
   Parameter:  
   `keyCode` - any of the Key class virtual key e.g. Key.VK_CONTROL  
  
   Example Usage:
   ```
   --simulate CONTROL+S key
   bot=Bot()
   --hold CONTROL+S
   bot:keyDown(Key.VK_CONTROL)
   bot:keyDown(Key.VK_S)
   bot:sleep(100)
   --release CONTROL+S
   bot:keyUp(Key.VK_CONTROL)
   bot:keyUp(Key.VK_S)
   ```
### `keyDown(letter)`
Description:  
  press and hold the letter specified([a-z])
  
   Parameter:  
   `letter` - one letter e.g. 'a' or 'b'  
  
   Example Usage:
   ```
   bot=Bot()
   bot:keyDown("a")
   bot:keyUp("a")
   bot:keyDown("b")
   bot:keyUp("b")
   ```
### `keyUp(letter)`
Description:  
  release the letter specified([a-z])
  
   Parameter:  
   `letter` - one letter e.g. 'a' or 'b'  
  
   Example Usage:
   ```
   bot=Bot()
   bot:keyDown("a")
   bot:keyUp("a")
   bot:keyDown("b")
   bot:keyUp("b")
   ```
### `getScreenCenter()`
Description:  
  return a location that is the center of the screen
  
   Returns:  
   `Location` - the coordinates of this object is the center of the screen(x,y) 
   Example Usage:
   ```
   bot=Bot()
   screenCenter=bot:getScreenCenter()
   bot:click(screenCenter)
   ```
### `sleep()`
Description:  
  wait for 3 seconds
  
   Example Usage:
   ```
   bot=Bot()
   screenCenter=bot:getScreenCenter()
   bot:click(screenCenter)
   bot:sleep()
   bot:type("I'm handsome me boy its true")
   ```
### `sleep(ms)`
Description:  
  wait for a certain milliseconds given by the parameter
  
   Parameter:  
   `ms`-milliseconds to wait  
  
   Example Usage:  
   ```
   bot=Bot()
   screenCenter=bot:getScreenCenter()
   bot:click(screenCenter)
   bot:sleep(500) --500ms or 0.5 second
   bot:type("I'm handsome me boy its true")
   ```
### `imageExists(imageName,currentFunction,isTextLog)`
Description:  
  detect image on the whole screen and returns true if found or false if image is not found on the whole screen
  
   Parameters:  
   `imageName` - the name of the image with the .png extension e.g. "number9.png"  
  
   `currentFunction` - any string you like as a title of the currently executing bot e.g. "[Photoshop Bot]"  
  
   `isTextLog` - when true display "[Photoshop Bot]detecting:number9.png" on the logs else does not display anything on the logs  
  
  
   Returns:  
   `boolean` - true if the image is found, false otherwise
  
   Example Usage:  
   ```
   bot=Bot()
   if bot:imageExists("number9.png","[Calculator Bot]",true) do
     bot:clickLastMatch()
   end
   ```
### `imageExists(imageName,currentFunction,isTextLogs,comparePercentage)`
Description:  
  detect image on the whole screen with certain compare percentage(e.g. 0.7). Comparing images on the screen returns a value of 0-1(e.g. 0.8,the algorithm is 80% sure the image exists on the screen) when the return value  is greater than the compare percentage the function returns true  
  
   Parameters:  
   `imageName` - the name of the image with the .png extension e.g. "number9.png"  
  
   `currentFunction` - any string you like as a title of the currently executing bot e.g. "[Photoshop Bot]"  
  
   `isTextLog` - when true display "[Photoshop Bot]detecting:number9.png" on the logs else does not display anything on the logs  
  
   `comparePercentage` - use against the percentage return after the algorithm compared the image. The value of this parameter can be 0.1 to 1.0
  
   
Returns:  
   `boolean` - true if the image is found, false otherwise
  
   Example Usage:  
   ```
   bot=Bot()
   --make sure the algorithm is 91% sure the image exists default is 70% without comparePercentage parameter  
   if bot:imageExists("number9.png","[Calculator Bot]",true,0.9) do 
     bot:clickLastMatch()
   end
   ```
### `imageExists(region,imageName,currentFunction,isTextLog)`
Description:  
  detect image on a certain region of the screen,returns true if found or false if image is not found on a certain region of the screen
  
   Parameters:  
   `region` - a `Region` object specifying a region on the screen(x,y,w,h)  
  
   `imageName` - the name of the image with the .png extension e.g. "number9.png"  
  
   `currentFunction` - any string you like as a title of the currently executing bot e.g. "[Photoshop Bot]"  
  
   `isTextLog` - when true display "[Photoshop Bot]detecting:number9.png" on the logs else does not display anything on the logs  
  
  
   Returns:  
   `boolean` - true if the image is found on the region specified, false otherwise
  
   Example Usage:  
   ```
   bot=Bot()
   calculatorRegion=Region(765,925,100,200)
   if bot:imageExists(calculatorRegion,"number9.png","[Calculator Bot]",true) do
     bot:clickLastMatch()
   end
   ```
### `imageExists(region,imageName,currentFunction,isTextLog,comparePercentage)`
Description:  
  detect image on the region of the screen with certain compare percentage(e.g. 0.7). Comparing images on the screen returns a value of 0-1(e.g. 0.8,the algorithm is 80% sure the image exists on the screen) when the return value  is greater than the compare percentage the function returns true  
  
   Parameters:  
   `region` - a `Region` object specifying a region on the screen(x,y,w,h)  
  
   `imageName` - the name of the image with the .png extension e.g. "number9.png"  
  
   `currentFunction` - any string you like as a title of the currently executing bot e.g. "[Photoshop Bot]"  
  
   `isTextLog` - when true display "[Photoshop Bot]detecting:number9.png" on the logs else does not display anything on the logs  
  
   `comparePercentage` - use against the percentage return after the algorithm compared the image. The value of this parameter can be 0.1 to 1.0
  
   
Returns:  
   `boolean` - true if the image is found inside the region specified, false otherwise
  
   Example Usage:  
   ```
   bot=Bot()
   calculatorRegion=Region(825,765,100,200)
   --make sure the algorithm is 91% sure the image exists default is 70% without comparePercentage parameter  
   if bot:imageExists(calculatorRegion,"number9.png","[Calculator Bot]",true,0.9) do 
     bot:clickLastMatch()
   end
   ```
### `getLastMatch()`
Description:  
  returns the last match after using imageExists function as a `Match` object
  
  Returns:  
   `Match` - a `Match` object  
  
   Example Usage:
   ```
   bot=Bot()
   match=nil
   if bot:imageExists("image.png","[Bot]",true) then
    match=bot:getLastMatch()
   end
   --add offset value to the match
   if match ~= nil then
    match:setX(match:getX()+25)
    bot:click(match)
   end
   ```
### `findAll(region,imageName)`
Description:  
  detect all occurences of an image in a region, it returns the number of matches as a number
  
   Parameters:  
   `region` - a `Region` object specifying a region on the screen(x,y,w,h)  
  
   `imageName` - the name of the image with the .png extension e.g. "number9.png"  
  
   
Returns:  
   `number` - returns the number of matches found as an int
  
   Example Usage:  
   ```
   detectedMatches=0
   region=Region(25,25,150,150)
   while detectedMatches<=0 do
    detectedMatches=findAll(region,"image.png")
   end
   ```
### `getLastFind(i)`
Description:  
  when using findAll it create a table of location objects, you can use this function to get the location at index `i`, remember that lua starts in index 1 instead of 0
  
   Parameters:  
   `i` - index of the table created by the `findAll` function, remember that lua starts in index 1 instead of 0
  
   
Returns:  
   `Location` - a `Location` object
  
   Example Usage:  
   ```
   bot=Bot()
   detectedMatches=0
   region=Region(25,25,150,150)
   while detectedMatches<=0 do
    detectedMatches=bot:findAll(region,"image.png")
   end
   for i=1,detectedMatches do
     bot:click(bot:getLastFind(i))
   end
   ```
### `setImagePath(path)`
Description:  
  set the image path using the current directory + the path parameter. For example the bot is at "C:/Documents/", calling this function with `setImagePath("lua/bot_images/")` sets the absolute image path as "C:/Documents/lua/bot_images/".
  
   Parameters:  
   `path` - a string as the path of the image folder
  
   Example Usage:  
   ```
   bot=Bot()
   bot:setImagePath("lua/bot_images/") -- sets the image path as current path + the parameter of this function
   ```