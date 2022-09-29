# Constructor
[Bot()](#bot)

# Methods/Functions
[click(location)](#clicklocation)  
[click(region)](#clickregion)  
[click(match)](#clickmatch)  
[click(location,msWait)](#clicklocationmswait)  
[clickLastMatch()](#clicklastmatch)  
rightClick(location)  
rightClick(region)  
rightClick(match)  
rightClick(location,msWait)  
rightClickLastMatch()  
mouseUp(button)  
mouseDown(button)  
mouseMove(location)  
type(letters)  
type(letters,msWaitEachLetters)  
type(keyCode)  
keyDown(keyCode)  
keyUp(keyCode)  
keyDown(letter)  
keyUp(letter)  
getScreenCenter()  
sleep()  
sleep(ms)  
imageExists(imageName,currentFunction,isTextLog)  
imageExists(imageName,currentFunction,isTextLogs,comparePercentage)  
imageExists(region,imageName,currentFunction,isTextLog)  
imageExists(region,imageName,currentFunction,isTextLog,comparePercentage)  
getLastMatch()  
findAll(region,imageName)  
getLastFind(i)  
setImagePath(path)  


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
   location - a `Location` object
   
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
   region -a `Region` object
   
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
   match - a `Match` object
   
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
   location -a `Location` object  
   msWait -a number use for waiting after clicking the location e.g. 1000 for 1 second  
  
   Example Usage:
   ```
   match=Match(250,250,20,15) --x,y,w,h
   bot=Bot()
   bot:click(match)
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
