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
```
## Declarations
```
inline_const_decl := "const" whitespace consts
consts := identifier "=" any [ "," consts ]

var_name := gvar | adma  | lvar | identifier
var_type_primitive := "int" | "float" | "string" | "longstring"
var_type := var_type_primitive | class_names

typed_var_decl := var_type_primitive whitespace typed_vars
typed_vars := typed_var_name [ "=" any ] [ "," typed_vars ]
typed_var_name := var_name [ "[" ( int_number | identifier )  "]" ]

var_decl := "var" whitespace vars
vars := var_name ":" ( var_type | var_type_array )
var_type_array := "array" int_number "of" var_type 
```
