### Class
 Else statements are used to group code that runs when an If statement fails.
 * Define an else using: Else []

 * You can put the else statement on the same line as the end grouping symbol or on the next line.
```javascript
} Else {
```
```javascript
}
Else {
```

```javascript
PlayerEvent ['Join']
 IfPlayer ['NameEquals'] (Text('ArtificialLegacy')) <%default%> {
  PlayerAction ['SendMessage'] (Text('A developer has joined!')) <%all%>;
 } Else {
  PlayerAction ['SendMessage'] (Text('Someone joined...')) <%all%>;
 }
```