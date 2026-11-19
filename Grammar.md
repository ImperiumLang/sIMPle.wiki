# Grammar Definitions

This page details the grammar and functionality decided for sIMPle.

## Main Function

Any sImple main function will have the following appearance. The main function is the entry point of all applications.

```txt
fn main(<type> <symbol>, <type> <symbol>): <Rtype> {
 <statements>
}
```

## Variable declarations

Variable declaration will look like the following

```txt
<type> <symbol> <operator> <symbol>
```

Note currently the only `<operator>` tag supported in the position above will be `=`

## Expresssions

For this implementation we aim to support

```txt
if (<condition>) {
<statement>
} else if(<condition>) {
<statement>
} else {
<statement>
}
```

We will also support one loop type

```txt
while(<condition>) {
<statement>
}
```

## Statements

All statements must end with a `;` unless part of a `<condition>`

## Operators

We will support the following operators for `<conditions>`

```txt
==
>=
<=
<
>
```

For assignment we support

```txt
=
```

Note for all assignment RAII is required.

## Translation Unit linking

To import or export information from a translation unit we will use the following key words

```txt
import
export
```

## Comments

We support the following comment styles

```txt
// Comment

/* 
Comment
*/

/** 
doxygen
*/
```

## Memory

We would like to allow the user to request heap allocated memory. This will be done through the following keywords

```txt
request
requestShared
```

Note `request` returns something similar to a unique ptr and `requestShared` will be similar to a share ptr or a weak ptr.

## IO

We have not defined the grammar for I/O put would like to take in command line args and print to standard out.

## Primatives

We will have the following primatives

```txt
yeet 
int64
float
bool
char
int16
```
