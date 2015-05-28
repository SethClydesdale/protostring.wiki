[<< Back to Case Manipulation Methods](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Case-Manipulation-Methods)

### Examples

Converting movie and book names into title case.
```javascript
'the wizard of oz'.toTitleCase(); // returns 'The Wizard of Oz'
'war of the worlds'.toTitleCase(); // returns 'War of the Worlds'
```

Using the ignore parameter to change the casing method to Start Case.
```javascript
'the wizard of oz'.toTitleCase(true); // returns 'The Wizard Of Oz'
'war of the worlds'.toTitleCase(true); // returns 'War Of The Worlds'
```

### Description

Using this method on a string will capitalize the first letter of each word, except for certain subsets. Passing ``true`` or ``1`` as the parameter will ignore this rule, therefore capitalizing all words regardless of function. It can be used to titleize a string of text for use as a heading, title, etc..

### Syntax

```javascript
String.toTitleCase(ignore);
```

### Parameters

| Parameter | Description |
| :--------- | :---------- |
| **ignore** | A boolean value specifying that you want to ignore articles, conjunctions, and prepositions, by changing the casing method to Start Case. Setting this to ``true`` would return "War **o**f **t**he Worlds" as "War **O**f **T**he Worlds" |