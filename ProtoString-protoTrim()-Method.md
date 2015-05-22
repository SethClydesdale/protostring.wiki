[<< Back to Polyfill Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Polyfill-Methods)

### Demonstration

Trimming a string of whitespace on numerous sides.
```javascript
var str = '    Hello world !    ';

/*** Trim both sides ***/
str.protoTrim(); // returns 'Hello world !'

/*** Trim only the left side ***/
str.protoTrim('left'); // returns 'Hello world !    '

/*** Trim only the right side ***/
str.protoTrim('right'); // returns '    Hello world !'
```

### Definition

The ``protoTrim`` method can be used as a polyfiller for the native ``trim``, ``trimLeft``, and ``trimRight`` methods. It's used to trim white space on a specific side, or both sides of a string.

### Syntax

```javascript
String.protoTrim(param);
```

### Parameters

| Parameter | Definition |
| :--------- | :---------- |
| **param** | A string which determines the side of the string to be trimmed. Possible values are ``left`` and ``right``. Trims both sides of the string if left undefined. |