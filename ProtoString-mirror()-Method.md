[<< Back to Miscellaneous Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Miscellaneous-Methods)

### Demonstration

Mirroring and unmirroring text.
```javascript
'backwards master'.mirror(); // returns 'retsam sdrawkcab'
'retsam sdrawkcab'.mirror(); // returns 'backwards master'
```

### Definition

Mirrors a string of text so that it displays backwards. You can use the method again on a mirrored string, to unmirror the text, so that it's readable to non-backwards-reading-humans.

### Syntax

```javascript
String.mirror();
```