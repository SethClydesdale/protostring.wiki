[<< Back to Polyfill Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Polyfill-Methods)

### Example

Trimming a string of whitespace on both sides, as well as a specific side when specified.
```javascript
var str = '    Hello world !    ';

/*** Trim both sides ***/
str.protoTrim(); // returns 'Hello world !'

/*** Trim only the left side ***/
str.protoTrim('left'); // returns 'Hello world !    '

/*** Trim only the right side ***/
str.protoTrim('right'); // returns '    Hello world !'
```

### Description

The ``protoTrim`` method can be used as a polyfiller for the native [trim()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/Trim), [trimLeft()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/TrimLeft), and [trimRight()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/TrimRight) methods. It's used to trim whitespace on a specific side, or both sides of a string.

### Syntax

```javascript
String.protoTrim(param);
```

### Parameters

| Parameter | Description |
| :--------- | :---------- |
| **param** | A string which determines the side of the string to be trimmed. Possible values are ``left``, ``right``, and ``both``. Defaults to ``both`` if left undefined. |