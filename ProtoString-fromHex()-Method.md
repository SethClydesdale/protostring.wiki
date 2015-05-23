[<< Back to Conversion Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Conversion-Methods)

### Example

Decoding a Hexadecimal encoded text string.
```javascript
'48 65 6c 6c 6f'.fromHex(); // returns 'Hello'
```

### Description

The fromHex() method was used to decode all hexadecimal encoded characters in a string. This method was dropped, so it's recommended to use [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) instead.

### Syntax

```javascript
String.fromHex();
```

### Information
You can find the source for the old conversion methods [here](https://github.com/SethClydesdale/protostring/blob/master/archive/old-conversion-methods.js).