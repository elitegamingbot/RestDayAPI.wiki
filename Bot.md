# Constructor
Bot()

# Methods/Functions
click(location)  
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


# `Bot()`  
   -Use for initializing a bot object. The object and use the mouse and keyboard functions  
     
   Example:  
   ```
   location=Location(25,25)
   bot=Bot()
   bot:click(location)
   ```
 
 
