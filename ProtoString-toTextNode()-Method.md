[<< Back to DOM Node Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-DOM-Node-Methods)

### Demonstration

Converting a string of text into a text node, and appending it to the body.
```javascript
document.body.appendChild('A simple text node !'.toTextNode());
```

### Definition

The ``toTextNode`` method converts a string of text into a text node with ``document.createTextNode``. This node can then be appended to any element in the HTML DOM.

### Syntax

```javascript
String.toTextNode();
```