[<< Back to DOM Node Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-DOM-Node-Methods)

### Demonstration

Cleaning a string of text, so that it can be used as a valid identifier.
```javascript
var id = 'my identifier!'.cleanId(); // returns 'my-identifier'
var node = document.createElement('DIV');

node.id = id; // apply the cleaned string as the ID
```

### Definition

The ``cleanId`` method can be used to clean a string of text, so that it can later be used as the id or href attribute of an element. This method removes characters considered "illegal." All alphabetical characters are kept, as well as dashes and underscores, whereas whitespace is converted to a dash and illegal characters are stripped.

### Syntax

```javascript
String.cleanId();
```