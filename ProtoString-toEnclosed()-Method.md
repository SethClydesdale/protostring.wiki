[<< Back to Conversion Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Conversion-Methods)

### Example

Converting alphanumerics into enclosed alphanumerics. 
```javascript
'Coffee'.toEnclosed(); // returns 'Ⓒⓞⓕⓕⓔⓔ'
'Number 1'.toEnclosed(); // returns 'Ⓝⓤⓜⓑⓔⓡ ①'
'Hello world!'.toEnclosed(); // returns 'Ⓗⓔⓛⓛⓞ ⓦⓞⓡⓛⓓ!'
```

### Description

The ``toEnclosed`` method converts all Alphanumeric characters into Enclosed Alphanumeric characters. Characters that cannot be converted to an enclosed character will maintain their appearance.

### Syntax

```javascript
String.toEnclosed();
```