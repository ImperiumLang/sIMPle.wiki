# Tokens

We define the following tokens (WIP)

| Token Type | Regular Expression | Example |
| ---------- | ------------------ | ------- |
| IDENTIFIER | \[a-zA-Z\_\]\[a-zA-Z0-9\_\]\* | my\_variable, MyClass, \_internal |
| INTEGER_LITERAL | \[0-9\]+ | 123, 0, 42 |
| FLOAT_LITERAL | \[0-9\]+\.\[0-9\]+ | 3.14, 0.0, 100.5 |
| STRING_LITERAL | "\[^"\]\*" | "hello, world", "" |
| KEYWORD_ARTIFACT | artifact | artifact: executable; |
| KEYWORD_MODULE | module | module my_app; |
| KEYWORD_IMPORT | import | import std.io; |
| KEYWORD_EXPORT | export | export fn my_func() -> void {} |
| KEYWORD_FN | fn | fn main() -> i32 {} |
| KEYWORD_STRUCT | struct | struct Point { x: f64, y: f64 } |
| KEYWORD_CLASS | class | class Shape {...} |
| KEYWORD_SHARED | shared | let p: shared\<i32\> =...; |
| KEYWORD_UNSAFE | unsafe | unsafe {...} |
| KEYWORD_MUT | mut | let mut x: i32 = 5; |
| KEYWORD_LET | let | let x: i32 = 5; |
| KEYWORD_IF | if | if (condition) {...} |
| KEYWORD_ELSE | else | else {...} |
| KEYWORD_FOR | for | for item in collection {...} |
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