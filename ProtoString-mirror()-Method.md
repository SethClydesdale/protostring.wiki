[<< Back to Miscellaneous Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Miscellaneous-Methods)

### Examples

Mirroring text and unmirroring mirrored text.
```javascript
'writing backwards is fun'.mirror(); // returns 'nuf si sdrawkcab gnitirw'
'nuf si sdrawkcab gnitirw'.mirror(); // returns 'writing backwards is fun'
```

Mirroring a smile reveals a frown, and mirroring a frown reveals a smile.
```javascript
':)'.mirror(); // returns '):'
'):'.mirror(); // returns ':)'
```

### Description

Mirrors a text string so that it displays backwards. You can use the method again on a mirrored string, to unmirror the text, so that it's readable to non-backwards-reading-humans.

### Syntax

```javascript
String.mirror();
```