# GUIDgen documentation

## GUIDgen custom format strings.
### Format strings description
The "User format (...)" option under the "GUID format" combo box enables a user to generate custom strings basing on the format string given. Format string edit control ("User format string (...)") is enabled when the "User format (...)" option is selected. The GUID string generator parses the format string and generates formatted output accordingly.

The format string reminds the printf format string and consists of characters and format specifiers. Characters are stored as is, while format specifiers access components of GUID binary data and format the value into the destination string (except the `%{s'string'}` format specifier which doesn't access binary data).

General format of data access specifiers is `%{[0][<width>][!]<size><index>}`:
- the `'0'` character specifies that the resulting number is prefixed by one or '0' characters if number of digits is less than the field width;
- the `<width>` field specifies the minimum width of the formatted string, in characters;
- the `'!'` means that the leading zeroes must be disabled. This option is needed when the user needs to ignore the state of `"Remove leading zero digits"` checkbox;
- the <size> field specifies the size of the binary data being accessed. There are three sizes represented with `'b'/'B'` (1 byte), `'w'/'W'` (2 bytes) and `'d'/'D'` (4 bytes). Lowercase \<size\>s will generate lowercase hexadecimal numbers, uppercase \<size\>s will generate uppercase numbers;
- the `<index>` field specifies zero-based index of the data element. For one byte data, the `<index>` field can take values 0..15, for two byte data valid values are 0..7, for four byte data index can take values 0..3.

Additional format specifier `%s`, added for compatibility purposes, takes one parameter and outputs exactly the string given, surrounding it with `<<` and `>>` characters. The format is `%{s'string'}` where <string> is any sequence of characters that doesn't contain `'\''`. If the `"Use << and >> around template names"` option is active, output string will be formatted as `<<string>>`, otherwise it's just `string`.

The following table summarizes all supported format specifiers.

| Format       | Description |
| ------------ | --------------------------- |
| `%{b#}`      | Lowercase 1-byte value at byte offset `#` (0..15) |
| `%{B#}`      | Uppercase 1-byte value at byte offset `#` (0..15) |
| `%{d#}`      | Lowercase 4-byte value at 4-byte offset `#` (0..3) |
| `%{D#}`      | Uppercase 4-byte value at 4-byte offset `#` (0..3) |
| `%{s'str'}`  | Immediate string 'str' optionally surrounded with `<<` and `>>` |
| `%{w#}`      | Lowercase 2-byte value at 2-byte offset `#` (0..7) |
| `%{W#}`      | Uppercase 2-byte value at 2-byte offset `#` (0..7) |

### Examples

* Standard registry GUID format:  
`{%{!D0}-%{!W2}-%{!W3}-%{!B8}%{!B9}-%{!B10}%{!B11}%{!B12}%{!B13}%{!B14}%{!B15}}`
* C++ style GUID format:  
`"// {%{!D0}-%{!W2}-%{!W3}-%{!B8}%{!B9}-%{!B10}%{!B11}%{!B12}%{!B13}%{!B14}%{!B15}}\r\n"`  
`"static const GUID %{s'Name'} = { 0x%{d0}, 0x%{w2}, 0x%{w3}, { 0x%{b8}, 0x%{b9}, 0x%{b10}, 0x%{b11}, 0x%{b12}, 0x%{b13}, 0x%{b14}, 0x%{b15} } };"`
