[<< Back to Miscellaneous Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Miscellaneous-Methods)

### Example
 
Escaping regexp characters.
```javascript
'Would you like ${food}?'.escapeRegExp(); // returns 'Would you like \$\{food\}\?'
```

### Description

The ``escapeRegExp`` method escapes special characters used in regular expressions. This can be used to clean a string before inserting it into a regular expression object.

### Syntax

```javascript
String.escapeRegExp();
```