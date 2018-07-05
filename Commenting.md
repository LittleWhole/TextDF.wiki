Comments are a major part in making code easy to read and easier to debug.
* Add a comment using : /* Hello World */
```javascript
PlayerEvent ['Join']
 Var ['Increment'] (Var('%default% joins'), Number(1)) <%global%>; /* increment the joins var */
 PlayerAction ['SendMessage'] (Text('You have joined'), Var('%default% joins'), Text(times.)) <%default%>; /* send joins var as message */
```
Comments can be added between methods.
```javascript
PlayerEvent ['Join']
 Var ['Increment'] /* here */ (Var('%default% joins'), Number(1)) /* and here */ <%global%>;
 PlayerAction ['SendMessage'] (Text('You have joined'), Var('%default% joins'), Text(times.)) <%default%>;
```
