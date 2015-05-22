# Conversion Methods
Originally ProtoString offered 4 conversion types, each with 2 methods to convert to and from the encoding type. This was changed shortly after the addition of the fourth conversion type, by including all type conversions into 2 separate methods; 1 for encoding and 1 for decoding. Below, you will discover how to utilize both the encoding and decoding methods. If you're curious about the past, I've also included information on the older methods which are still available via the [archive](https://github.com/SethClydesdale/protostring/tree/master/archive).

| Method | Description |
| :---------- | :---------- |
| [encodeAs()](#inprogress) | Encodes a string of text as Decimal, Hex, Binary, or HTML entity numbers. |
| [decodeAs()](#inprogress) | Decodes a string of text that has been encoded as Decimal, Hex, Binary, or HTML entity numbers. |
| [toDecimal()](#inprogress) | *Dropped, use [encodeAs()](#inprogress) instead* |
| [fromDecimal()](#inprogress) | *Dropped, use [decodeAs()](#inprogress) instead* |
| [toHex()](#inprogress) | *Dropped, use [encodeAs()](#inprogress) instead* |
| [fromhex()](#inprogress) | *Dropped, use [decodeAs()](#inprogress) instead* |
| [toBinary()](#inprogress) | *Dropped, use [encodeAs()](#inprogress) instead* |
| [fromBinary()](#inprogress) | *Dropped, use [decodeAs()](#inprogress) instead* |
| [toEntity()](#inprogress) | *Dropped, use [encodeAs()](#inprogress) instead* |
| [fromEntity()](#inprogress) | *Dropped, use [decodeAs()](#inprogress) instead* |