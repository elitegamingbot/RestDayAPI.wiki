# Constructor
[Preferences](#preferences)

# Methods/Functions  
[put(key,value)](#putkeyvalue)  
[get(key,defaultValue)](#getkeydefaultvalue)  
[get(key)](#getkey)  
  
### `Preferences`  
   Description:  
   Use for saving key,value pair in the disk.
     
   Example Usage:  
   ```
   prefs=Preferences()
   prefs:put("numberOfTimes","5") -- save 5 to numberOfTimes key in the disk
   repeatTime=prefs:get("numberOfTimes") -- return "5"
   dungeonCount=prefs:get("dungeonCount","10") -- return the default value "10" because no key,value found on the disk
   ```
### `put(key,value)`  
   Description:  
   save the key value pair in the disk
   
   Parameter:  
   `key` - a string that will be use as a key  
   `value` - the value to be retrieve by the key  
     
   Example Usage:  
   ```
   prefs=Preferences()
   prefs:put("imUgly","no never")
   ```
### `get(key,defaultValue)`  
   Description:  
   returns the value saved by the key or returns the defaultValue parameter if no saved key,value is found in the disk
  
   Parameter:  
   `key` - a string that will be use as a key  
   `defaultValue` - the default value to be return when no key,value is found in the disk   
   
   Return:  
   `string` - returns the defaultValue or the value saved by the key  
  
   Example Usage:  
   ```
   prefs=Preferences()
   prefs:get("imHandsome","yes") -- returns "yes" because no key,value pair is found in the disk
   ```
### `get(key)`  
   Description:  
   returns the value saved by the key or returns an empty string ""
  
   Parameter:  
   `key` - a string that will be use as a key   
   
   Return:  
   `string` - returns "" or the value saved by the key 
  
   Example Usage:  
   ```
   prefs=Preferences()
   prefs:get("imHandsome")
   ```
