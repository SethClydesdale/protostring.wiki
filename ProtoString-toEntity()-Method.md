[<< Back to Conversion Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Conversion-Methods)

### Demonstration

Basic example of encoding each character in a string of text as an HTML entity number.
```javascript
'&$♥♠♣'.toEntity(); // returns '&#38;&#36;&#9829;&#9824;&#9827;'
```

### Definition

The toEntity() method was used to encode all characters in a string as an HTML entity number. This method was dropped, so it's recommended to use [encodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-encodeAs%28%29-Method) instead.

### Syntax

```javascript
String.toEntity();
```

### Information
You can find the source for the old conversion methods [here](https://github.com/SethClydesdale/protostring/blob/master/archive/old-conversion-methods.js).