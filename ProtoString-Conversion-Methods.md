[<< Back to ProtoString Method Reference](https://github.com/SethClydesdale/protostring/wiki/ProtoString-Methods)

The conversion methods allow you to convert strings into other characters, data types, or encode the characters in a string as their character code counterpart. A decoding method is also provided, so that you can decode encoded text strings.

### Conversion Methods
| Method | Description |
| :---------- | :---------- |
| [encodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-encodeAs%28%29-Method) | Encodes a text string as Decimal, Hex, Binary, or HTML entity numbers. |
| [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) | Decodes a text string that has been encoded as Decimal, Hex, Binary, or HTML entity numbers. |
| [toEnclosed()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-toEnclosed%28%29-Method) | Converts Alphanumeric characters into Enclosed Alphanumeric characters. |
| [toLatin()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-toLatin%28%29-Method) | Converts accented and some special characters to basic Latin. |
| [toObject()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-toObject%28%29-Method) | Converts a string literal into an object. |


### Dropped Conversion Methods
The following methods are no longer available in the main ``protostring.js`` file. They are however, still available via the [archive](https://github.com/SethClydesdale/protostring/tree/master/archive), but it's recommended that you use the [encodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-encodeAs%28%29-Method) and [decodeAs()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-decodeAs%28%29-Method) methods instead.

| Method | Description |
| :---------- | :---------- |
| [toDecimal()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-toDecimal%28%29-Method) | Encodes all characters in a string as their Decimal counterpart. |
| [fromDecimal()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-fromDecimal%28%29-Method) | Decodes all characters in a string that have been encoded as Decimal. |
| [toHex()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-toHex%28%29-Method) | Encodes all characters in a string as their Hexadecimal counterpart. |
| [fromhex()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-fromHex%28%29-Method) | Decodes all characters in a string that have been encoded as Hexaecimal. |
| [toBinary()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-toBinary%28%29-Method) | Encodes all characters in a string as their Binary counterpart. |
| [fromBinary()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-fromBinary%28%29-Method) | Decodes all characters in a string that have been encoded as Binary. |
| [toEntity()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-toEntity%28%29-Method) | Encodes all characters in a string as an HTML entity number. |
| [fromEntity()](https://github.com/SethClydesdale/protostring/wiki/ProtoString-fromEntity%28%29-Method) | Decodes all characters in a string that have been encoded as an HTML entity number. |