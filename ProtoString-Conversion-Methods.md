Originally ProtoString offered 4 conversion types, each with 2 methods to convert to and from the encoding type. This was changed shortly after the addition of the fourth conversion type, by including all type conversions into 2 separate methods; 1 for encoding and 1 for decoding. Below, you will discover how to utilize both the encoding and decoding methods. If you're curious about the past, I've also included information on the older methods which are still available via the [archive](https://github.com/SethClydesdale/protostring/tree/master/archive).

| Method | Definition |
| :---------- | :---------- |
| [encodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-encodeAs%28%29-Method) | Encodes a string of text as Decimal, Hex, Binary, or HTML entity numbers. |
| [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) | Decodes a string of text that has been encoded as Decimal, Hex, Binary, or HTML entity numbers. |
| [toDecimal()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-toDecimal%28%29-Method) | *Dropped, use [encodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-encodeAs%28%29-Method) instead* |
| [fromDecimal()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-fromDecimal%28%29-Method) | *Dropped, use [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) instead* |
| [toHex()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-toHex%28%29-Method) | *Dropped, use [encodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-encodeAs%28%29-Method) instead* |
| [fromhex()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-fromHex%28%29-Method) | *Dropped, use [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) instead* |
| [toBinary()](#inprogress) | *Dropped, use [encodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-encodeAs%28%29-Method) instead* |
| [fromBinary()](#inprogress) | *Dropped, use [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) instead* |
| [toEntity()](#inprogress) | *Dropped, use [encodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-encodeAs%28%29-Method) instead* |
| [fromEntity()](#inprogress) | *Dropped, use [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) instead* |