[<< Back to Miscellaneous Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Miscellaneous-Methods)

### Examples
 
Numbering each newline.
```javascript
'Coffee\nCream\nSugar'.enumerateLines();

// returns the following string
`1. Coffee
2. Cream
3. Sugar`
```

Passing ``true`` as the parameter will start the listing at 0.
```javascript
'Coffee\nCream\nSugar'.enumerateLines(true);

// returns the following string
`0. Coffee
1. Cream
2. Sugar`
```

### Description

The ``enumerateLines`` method numbers out each line by placing a number at the beginning of newlines. The listing starts at 1, however, if specified it can start at 0.

### Syntax

```javascript
String.enumerateLines(zero);
```
 
### Parameters
 
| Parameter | Description |
| :--------- | :---------- |
| **zero** | A boolean value that specifies the listing should be zero-based. If set to ``true`` the first line will be numbered 0. Defaults to listing the first line as 1 if left undefined. |