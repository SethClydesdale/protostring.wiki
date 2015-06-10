[<< Back to Miscellaneous Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Miscellaneous-Methods)

### Examples
 
Indenting newlines with a tab.
```javascript
'Coffee\nCream\nSugar'.indent();

/* returns
	Coffee
	Cream
	Sugar
*/
```

Passing a number as the first parameter will indent each newline ***n*** times.
```javascript
'Coffee\nCream\nSugar'.indent(3);

/* returns
			Coffee
			Cream
			Sugar
*/
```

Passing a string as the second parameter allows you to redefine the indentation character.
```javascript
'Coffee\nCream\nSugar'.indent(1, '• ');

/* returns
• Coffee
• Cream
• Sugar
*/
```

### Description
 
The ``indent`` method can be used to indent the beginning of each newline with a tab. Passing a string as the second parameter will allow you to change the indentation character.

### Syntax

```javascript
String.indent(amount, spacer);
```
 
### Parameters
 
| Parameter | Description |
| :--------- | :---------- |
| **amount** | A number which represents the size of the indentation. Passing 3 will add 3 spaces to the beginning of each line. Defaults to 1. |
| **spacer** | A string which represents the indentation character. Defaults to a tab if left undefined. |