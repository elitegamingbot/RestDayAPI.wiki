# Constructor
[Bot()](#bot)

# Methods/Functions
[click(location)](#clicklocation)  
click(region)  
click(match)  
click(location,msWait)  
clickLastMatch()  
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
   Description:click at a given x,y coordinates of the location object  

   Parameter:  
   -`Location` object
   
   Example Usage:
   ```
   location=Location(50,50)
   bot=Bot()
   bot:click(location)
   ```
  
   
    
 
 
