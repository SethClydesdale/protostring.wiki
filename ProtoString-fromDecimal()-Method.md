[<< Back to Conversion Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Conversion-Methods)

### Demonstration

Basic example of decoding a text string that had its characters encoded as Decimal.
```javascript
'72 101 108 108 111'.fromDecimal(); // returns 'Hello'
```

### Definition

The fromDecimal() method was used to decode all decimal encoded characters in a string. This method was dropped, so it's recommended to use [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) instead.

### Syntax

```javascript
String.fromDecimal();
```

### Information
You can find the source for the old conversion methods [here](https://github.com/SethClydesdale/protostring/blob/master/archive/old-conversion-methods.js).