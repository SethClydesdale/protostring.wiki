[<< Back to Position Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Position-Methods)

### Examples

Shuffling the characters of a string.
```javascript
'string'.shuffle(); // returns 'gitsrn'
'javascript'.shuffle(); // returns 'ticaajvsrp'
```

Passing a number as the parameter will shuffle the string ***n*** times.
```javascript
'string'.shuffle(3); // returns 'rgsnit'
'javascript'.shuffle(4); // returns 'vipaartsjc'
```

### Description

The ``shuffle`` method shuffles the characters of a string, rendering it unreadable. A shuffled string can then be unshuffled with the [unshuffle()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-unshuffle%28%29-Method) method, or by continually shuffling a string's characters.

### Syntax

```javascript
String.shuffle(n);
```

### Parameters

| Parameter | Description |
| :--------- | :---------- |
| **n** | A number that specifies the number of times a string should be shuffled. Defaults to ``1`` if left undefined. |