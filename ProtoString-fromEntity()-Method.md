[<< Back to Conversion Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Conversion-Methods)

### Demonstration

Basic example of decoding a text string that had its characters encoded as HTML entity numbers.
```javascript
'&#38;&#36;&#9829;&#9824;&#9827;'.fromEntity(); // returns '&$♥♠♣'
```

### Definition

The fromEntity() method was used to decode all HTML entity numbers in a string. This method was dropped, so it's recommended to use [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) instead.

### Syntax

```javascript
String.fromEntity();
```

### Information
You can find the source for the old conversion methods [here](https://github.com/SethClydesdale/protostring/blob/master/archive/old-conversion-methods.js).