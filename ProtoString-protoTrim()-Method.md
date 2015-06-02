[<< Back to Polyfill Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Polyfill-Methods)

### Examples

Trimming a string of whitespace on both sides.
```javascript
'    Hello world !    '.protoTrim(); // returns 'Hello world !'
```

Passing ``left`` as the parameter will trim the left side of whitespace.
```javascript
'    Hello world !    '.protoTrim('left'); // returns 'Hello world !    '
```

Passing ``right`` as the parameter will trim the right side of whitespace.
```javascript
'    Hello world !    '.protoTrim('right'); // returns '    Hello world !'
```

### Description

The ``protoTrim`` method can be used as a polyfiller for the native [trim()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/Trim), [trimLeft()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/TrimLeft), and [trimRight()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/TrimRight) methods. It's used to trim whitespace on a specific side, or both sides of a string.

### Syntax

```javascript
String.protoTrim(type);
```

### Parameters

| Parameter | Description |
| :--------- | :---------- |
| **type** | A string which determines the side of the string to be trimmed. Possible values are ``left``, ``right``, and ``both``. Defaults to ``both`` if left undefined. |