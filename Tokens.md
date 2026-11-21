# Tokens

We define the following tokens (WIP)

| Token Type | Regular Expression | Example |
| ---------- | ------------------ | ------- |
| IDENTIFIER | \[a-zA-Z\_\]\[a-zA-Z0-9\_\]\* | my\_variable, MyClass, \_internal |
| INTEGER_LITERAL | \[0-9\]+ | 123, 0, 42 |
| FLOAT_LITERAL | \[0-9\]+\.\[0-9\]+ | 3.14, 0.0, 100.5 |
| STRING_LITERAL | "\[^"\]\*" | "hello, world", "" |
| KEYWORD_IMPORT | import | import std.io; |
| KEYWORD_EXPORT | export | export fn my_func() -> void {} |
| KEYWORD_FN | fn | fn main(): int64 {} |
| KEYWORD_SHARED | shared | shared\<int64\> p =...; |
| KEYWORD_UNSAFE | unique | unique<\int64\> p = ...; |
| KEYWORD_MUT | mut | mut int64 x = 5; |
| KEYWORD_DECL | type | int64 x = 5; |
| KEYWORD_IF | if | if (condition) {...} |
| KEYWORD_ELSE | else | else {...} |
| KEYWORD_WHILE | while | while (condition) {...} |
| KEYWORD_RETURN | return | return 0; |
| OPERATOR_PLUS | \+ | a + b |
| OPERATOR_MINUS | - | a - b |
| OPERATOR_STAR | \* | a * b |
| OPERATOR_SLASH | / | a / b |
| OPERATOR_ASSIGN | = | x = 5; |
| OPERATOR_EQ | == | a == b |
| OPERATOR_LT | < | a < b |
| OPERATOR_GT | > | a > b |
| PUNCT_LPAREN | \( | my_func(arg) |
| PUNCT_RPAREN | \) | my_func(arg) |
| PUNCT_LBRACE | \{ | if (true) {...} |
| PUNCT_RBRACE | \} | if (true) {...} |
| PUNCT_SEMICOLON | ; | let x = 5; |
| PUNCT_COLON | : | let x: i32; |
| PUNCT_COMMA | , | fn foo(a: i32, b: i32) |
| PUNCT_DOT | \. | my_object.field |
| PUNCT_ARROW | -> | my_ptr->field |
| PUNCT_AMPERSAND | & | let r = &x; |