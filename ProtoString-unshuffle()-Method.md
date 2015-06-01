[<< Back to Position Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Position-Methods)

### Examples

unshuffling a shuffled string.
```javascript
'gitsrn'.unshuffle(); // returns 'string'
'ticaajvsrp'.unshuffle(); // returns 'javascript'
```

Passing a number as the parameter will unshuffle the string ***n*** times.
```javascript
'rgsnit'.unshuffle(3); // returns 'string'
'vipaartsjc'.unshuffle(4); // returns 'javascript'
```

### Description

The ``unshuffle`` method reverses the results of the [shuffle()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-shuffle%28%29-Method) method. For example, If a string has been shuffled 5 times, it should be unshuffled 5 times.

### Syntax

```javascript
String.unshuffle(n);
```

### Parameters

| Parameter | Description |
| :--------- | :---------- |
| **n** | A number that specifies the number of times a string should be unshuffled. Defaults to ``1`` if left undefined. |