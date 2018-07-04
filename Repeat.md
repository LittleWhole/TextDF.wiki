### Class
Repeats grouped code based on instructed parameters.
Define a repeat using: Repeat []

### Sign Methods
* NTimes - Repeats code (N) times. (Number(Amount of iterations (1 - 100)))
* Forever - Loops forever.
* RepeatWhile - Repeats while a condition is true. (Text(If sign method), params(If sign method parameters))

```javascript
PlayerEvent ['Join']
 Repeat ['NTimes'] (5) {
  PlayerAction ['SendMessage'] (Text('Hello')) <%default%>;
 }
```