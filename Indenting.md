#### Indentation
   * When starting with an *event*, *loop* or *function* you must indent all of the code included in the event/loop/function.
   * Additionally you must indent *if*, *else* and *repeat* methods as well as grouping them.  
```javascript
PlayerEvent ['Sneak']
  /* Indented code will denote it is part of the PlayerEvent */
  PlayerAction ['LaunchUp'] (Number(20)) <%default_player%>;
PlayerAction ['LaunchForward'] (Number(20)) <%default_player%>; /* this is not part of the PlayerEvent, and does not function; is not part of any event, loop, or function */
```
* Code that isn't indented properly will throw an error and will stop the code reader.