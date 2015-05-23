[<< Back to Miscellaneous Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Miscellaneous-Methods)

### Example

Creating a range of characters with three different data types.
```javascript
/*** String based range ***/
var alphabet = String.charRange('A', 'Z'); // returns the alphabet 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'

/*** Array based range ***/
// Characters can be iterated or accessed by their index; charArray[0] returns 0
var charArray = String.charRange('0', '9', 'array'); // returns [0,1,2,3,4,5,6,7,8,9]

/*** Object based range ***/
// Characters can be accessed with their unicode ID; charObject.u65 returns A
var charObject = String.charRange('A', 'C', 'object'); // returns {u65:'A',u66:'B',u67:'C'}
```

### Description

The ``charRange`` method can be used to produce a range of characters as a string, array, or object. It returns all characters between the start and end point, including both the start and end characters. This is a static method, so it should always be used as ``String.charRange()``, and not as a method of a string object you created.

### Syntax

```javascript
String.charRange(alpha, omega, type);
```

### Parameters

| Parameter | Description |
| :--------- | :---------- |
| **alpha** | A string containing a single character that determines the starting point of the range. Defaults to character code ``0`` if left undefined. |
| **omega** | A string containing a single character that determines the ending point of the range. Defaults to character code 65535 if left undefined. |
| **type** | A string that determines the data type returned. Possible values are ``string``, ``array``, and ``object``. Defaults to string if left undefined. |