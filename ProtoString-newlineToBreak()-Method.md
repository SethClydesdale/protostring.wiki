[<< Back to DOM Node Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-DOM-Node-Methods)

### Examples

Converting newlines into breaks.
```javascript
'Coffee\nCream\nSugar'.newlineToBreak(); // returns 'Coffee<br/>Cream<br/>Sugar'
```

### Description

The ``newlineToBreak`` method converts newline characters into HTML break tags. This can be used to format text that contains newline characters for insertion into a DOM node.

### Syntax

```javascript
String.newlineToBreak();
```