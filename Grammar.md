## Base
```
digit := "0".."9"
int_number := digit ( digit )*
alpha := "a".."z" | "A".."Z" | "_"
whitespace := (" ")+
any := (.)+
```
## Declarations
```
typed_var_decl := typed_var_type whitespace typed_vars
typed_vars := name [ "=" any ] [ "," typed_vars ]
typed_var_type := "int" | "float" | "string" | "longstring"
typed_var_name := ( gvar | adma  | lvar | identifier ) [ "[" ( int_number | identifier )  "]" ]

inline_const_decl := "const" whitespace consts
consts := identifier "=" any [ "," consts ]
```

## Expressions

```
gvar := "$" ( digit | alpha  )+ 
adma := "&" int_number
lvar := int_number "@"
identifier := alpha ( alpha | digit )*
```