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