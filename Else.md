### Class
 Else statements are used to group code that runs when an If statement fails.
 * Define an else using: Else []

```javascript
PlayerEvent ['Join']
 IfPlayer ['NameEquals'] (Text('ArtificialLegacy')) <%default%> {
  PlayerAction ['SendMessage'] (Text('A developer has joined!')) <%all%>;
 } Else {
  PlayerAction ['SendMessage'] (Text('Someone joined...')) <%all%>;
 }
```