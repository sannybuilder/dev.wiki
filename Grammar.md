Whitespaces are optional unless specified otherwise. 
Rules below are valid for Sanny Builder 3.9.

## notation 
* `|` - one of
* `( )` - group
* `( )*` - zero or more
* `( )+` - one or more
* `""` - terminal
* `..` - range
* `.` - any character
* `[ ]` - zero or one (optional)
* `A..Z` - dynamic values (i.e. read from a config file)
* `#` - comments

## Base
```
digit := "0".."9"
alpha := "a".."z" | "A".."Z" | "_"
whitespace := (" ")+
eol := ("\n")+
any := (.)+
class_names = ..CLASS_NAMES # names from classes.db
```
## Expressions

```
identifier := alpha ( alpha | digit )*
const_name = identifier
literal_int := digit ( digit )*
var_global := "$" ( digit | alpha  )+ 
var_adma := "&" literal_int
var_local := literal_int "@"

var_name := var_global | var_local | var_adma | const_name
int_constant := literal_int | const_name

# arrays
typed_array_element := ( var_global | var_local | var_adma ) "(" var_name "," literal_int ( "i" | "f" | "s" | "v" )
untyped_array_element := var_name "[" ( var_name | int_constant ) "]"
```

## Declarations
```
consts := const_name "=" any [ "," consts ]
var_type_primitive := "int" | "float" | "string" | "longstring"
var_type := var_type_primitive | class_names
vars := var_name ":" ( var_type [ "=" any ] | "array" int_constant "of" var_type )
typed_vars := var_name [ ( "=" any | "[" int_constant "]" ) ] [ "," typed_vars ]
```

### [Constants](https://docs.sannybuilder.com/coding/constants)
```
inline_const_decl := "const" whitespace consts
const_decl_multi := "const" ( eol consts )+ eol "end"
```

### [Typed Vars](https://docs.sannybuilder.com/coding/variables#shorter-form-of-declaration)
```
typed_var_decl := var_type_primitive whitespace typed_vars
```

### [Variables](https://docs.sannybuilder.com/coding/variables#declaring-a-variable-type) and [Arrays](https://docs.sannybuilder.com/coding/arrays#array-declaration)
```
var_decl := "var" whitespace vars
var_decl_multi := "var" ( eol vars )+ eol "end"
```

## [Directives](https://docs.sannybuilder.com/coding/directives)
```
directive := "{$" identifier [whitespace any] "}"
```