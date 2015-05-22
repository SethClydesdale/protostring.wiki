[<< Back to Conversion Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Conversion-Methods)

### Demonstration

Basic example of decoding a text string that had its characters encoded as Binary.
```javascript
'1001000 1100101 1101100 1101100 1101111'.fromBinary(); // returns 'Hello'
```

### Definition

The fromBinary() method was used to decode all binary encoded characters in a string. This method was dropped, so it's recommended to use [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) instead.

### Syntax

```javascript
String.fromBinary();
```

### Information
You can find the source for the old conversion methods [here](https://github.com/SethClydesdale/protostring/blob/master/archive/old-conversion-methods.js).