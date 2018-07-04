### Grouping Syntax
 When using an *if*, *else* or a *repeat* statement all code inside must be grouped and indented.
 * Grouping symbols: {}

```javascript
PlayerEvent ['Join']
 IfPlayer ['NameEquals'] (Text('ArtificialLegacy')) <%default%> {
  PlayerAction ['SendMessage'] (Text('A developer has joined!')) <%all%>;
 } Else {
  PlayerAction ['SendMessage'] (Text('Some random person joined.')) <%all%>;
 }