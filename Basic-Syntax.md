### Syntax Symbols

  * sign method - []
  * parameters - ()
  * strings (text) - ''
  * end statement - ;
  * separate parameter - ,

  ```javascript
  PlayerEvent ['Join']
    PlayerAction ['GiveItems'] (Item(WATER_BUCKET), Item(LAVA_BUCKET), Item(MILK_BUCKET)) <%default_player%>;
    
  PlayerEvent ['Quit']
    PlayerAction ['SendDialogue'] (Text('Goodbye %default%'), Number(1)) <%all_player%>;
  ```

#### Sign Method Syntax

   * Classes are the main function and define what is going on, but each class is split into sign methods.
   ```javascript
      PlayerEvent ['Join']
  ```

   * Classes and the sign method are separated by a space. All sign methods are strings.

#### Parameters

   * Parameters define the input variables of the method class.
   ```javascript
      PlayerAction [SendMessage] (Text('Example'))
   ```
   * Separate parameters using the , symbol
   ```javascript
      PlayerAction [SendDialogue] (Text('Example1'), Text('Example2'))
   ``` 

#### Indentation
   * When starting with an *event*, *loop* or *function* you must indent all of the code included in the event/loop/function.
   * Additionally you must indent *if* and *else* methods as well as grouping them.  
```javascript
PlayerEvent ['Sneak']
  /* Indented code will denote it is part of the PlayerEvent */
  PlayerAction ['LaunchUp'] (Number(20)) <%default_player%>;
PlayerAction ['LaunchForward'] (Number(20)) <%default_player%>; /* this is not part of the PlayerEvent, and does not function; is not part of any event, loop, or function */
```
