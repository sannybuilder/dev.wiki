### notation 
* `|` - one of
* `( )` - group
* `( )*` - zero or more
* `( )+` - one or more
* `""` - terminal
* `..` - sequence
* `.` - any character
* `[ ]` - zero or one (optional)
* `A..Z` - dynamic values (i.e. read from a config file)

## Base
```
digit := "0".."9"
alpha := "a".."z" | "A".."Z" | "_"
whitespace := (" ")+
any := (.)+
class_names = ..CLASS_NAMES // names from classes.db
```
## Expressions

```
int_number := digit ( digit )*
gvar := "$" ( digit | alpha  )+ 
adma := "&" int_number
lvar := int_number "@"
identifier := alpha ( alpha | digit )*
int_constant := int_number  | identifier 
```
## Declarations
```
inline_const_decl := "const" whitespace consts
consts := identifier "=" any [ "," consts ]

var_name := gvar | adma  | lvar | identifier
var_type_primitive := "int" | "float" | "string" | "longstring"


typed_var_decl := var_type_primitive whitespace typed_vars
typed_vars := ( typed_var | typed_array ) [ "," typed_vars ]
typed_var := var_name [ "=" any ]
typed_array := var_name [ "[" int_constant "]" ]

var_decl := "var" whitespace vars
vars := var_name ":" ( var_type | var_type_array )
var_type := var_type_primitive | class_names
var_type_array := "array" int_constant "of" var_type 
```
