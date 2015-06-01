[<< Back to DOM Node Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-DOM-Node-Methods)

### Example

Converting a text string into a text node, and appending it to the body.
```javascript
document.body.appendChild('A simple text node !'.toTextNode());
```

### Description

The ``toTextNode`` method converts a text string into a text node with [document.createTextNode](https://developer.mozilla.org/en-US/docs/Web/API/Document/createTextNode). This node can then be appended to any element in the HTML DOM.

### Syntax

```javascript
String.toTextNode();
```