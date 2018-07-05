The `NOT` operator is used to invert the reading of an If statement or a select object statement.
* Surround the method class in ! to turn it into a `NOT` statement.

```javascript
PlayerEvent ['Join']
  IfPlayer [!'NameEquals'!] (Text('Jeremaster')) <%default%> {
    PlayerAction ['SendMessage'] (Text('Someone joined...')) <%all%>;
  } Else {
    PlayerAction ['GiveItems'] (Item(DIAMOND, 64)) <%all%>;
  }
```