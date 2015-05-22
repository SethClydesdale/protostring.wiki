[<< Back to DOM Node Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-DOM-Node-Methods)

### Demonstration

The text can be converted and appended to an element as much as you want, if the node is not assigned to a variable.
```javascript
var str = 'I\'m going to be innerHTML one day !';

/*** The content of str is set as the innerHTML content ***/
document.body.appendChild(str.toNode()); // appends a P node to the body
document.body.appendChild(str.toNode('STRONG')); // appends a STRONG node to the body
```

What's returned in the process is a DOM Node, so you can use all methods of the ``Node`` object when assigned to a variable. Note however, that you cannot append the node more than once this way.
```javascript
var str = 'I\'m STRONG and nobody can beat me !'.toNode('STRONG');
str.id = 'theStrongElementThatCould';
str.style.color = 'red';
document.body.appendChild(str);
```

### Definition

The ``toNode`` method converts a String of text into a DOM Node, with the text set as the innerHTML content. The method can be used to quickly apply a string of text to a Node for addition to the DOM.

### Syntax

```javascript
String.toNode(tag);
```

### Parameters

| Parameter | Definition |
| :--------- | :---------- |
| **tag** | A string which determines the HTML element that the string will be converted into. The value of the string should be the tag name of the element, such as ``P``, ``STRONG``, ``A``, etc.. The String is converted to a ``P`` element by default if left undefined. |