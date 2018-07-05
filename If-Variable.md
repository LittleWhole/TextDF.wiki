### Class
 If variable statements are used to compare a value with other values.
 * Define an if variable using: IfVar []

### Sign Methods
 * Equals - Checks if a value is equal to another value. (Var, Var)
 * NotEquals - Checks if a value is not equal to another value. (Var, Var)
 * Greater - Checks if a value is greater than another value. (Var, Var)
 * GreaterEquals - Checks if a value is greater than or equal to another value. (Var, Var)
 * Less - Checks if a value is less than another value. (Var, Var)
 * LessEquals - Checks if a value is less than or equal to another value. (Var, Var)
 * Range - Checks if a value is between 2 other values. (Var, Var(Range start), Var(Range end))
 * TextEquals - Checks if a text value is equal to another text item, upper and lower case is ignored. (Text, Text)
 * TextContains - Checks if a text value contains another text item. (Text, Text)

```javascript
PlayerEvent ['Join']
 IfVar ['Equals'] (Var('%default% joins'), Number(0)) <%default%> {
  PlayerAction ['SendMessage'] (Text('%default% joined for the first time!')) <%all%>