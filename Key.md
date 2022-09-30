# Fields  
For complete virtual keys refer to this [link](https://docs.oracle.com/javase/7/docs/api/java/awt/event/KeyEvent.html)


### `Key.VK_`  
   Description:  
   Use in `bot:keyDown(keyCode)`, `bot:keyUp(keyCode)` `bot:type(keyCode)` as a parameter  
     
   Example Usage:  
   ```
   --simulate CONTROL+S
   bot=Bot()
   bot:keyDown(Key.VK_CONTROL)
   bot:keyDown(Key.VK_S)
   bot:sleep()
   bot:keyUp(Key.VK_CONTROL)
   bot:keyUp(Key.VK_S)
   ```
