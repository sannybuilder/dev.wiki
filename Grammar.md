```pascal
type := "int" | "float" | "string" | "longstring"
name := ( gvar | adma  | lvar | identifier ) [ "[" ( int_number | identifier )  "]" ]
gvar := "$" ( digit | alpha  )+ 
adma := "&" int_number
lvar := int_number "@"
identifier := alpha ( alpha | digit )*
int_number := digit ( digit )*

digit := "0".."9"
alpha := "a".."z" | "A".."Z" | "_"
whitespace := (" ")+

typed_var_decl := type whitespace typed_vars
typed_vars := name [ "=" value ] [ "," typed_vars ]

inline_const_decl := "const" whitespace consts
consts := identifier "=" value [ "," consts ]
```