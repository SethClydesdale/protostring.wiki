[<< Back to Conversion Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Conversion-Methods)

### Example

Converting a string to basic latin.
```javascript
'Créme à l\'Orange'.toLatin(); // returns 'Creme a l'Orange'

'Bonne journée et à bientôt !'.toLatin(); // returns 'Bonne journee et a bientot !'
```

### Description

The ``toLatin`` method converts accented and some special characters to basic latin. It can be used to convert text input by users for an accurate comparison, or to simplify the string with basic characters.

### Syntax

```javascript
String.toLatin();
```