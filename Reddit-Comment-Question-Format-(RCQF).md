On this wiki page, I'll try to explain the RCQF. It is basically a language like `JSON`, `TOML`, `YAML`, `XML`, or `INI`
but these languages have different goals in mind. RCQF aims to be a simple format, trying to be as similar to the
natural way of writing a question in a comment. RCQF has one strange thing that it uses `@` instead of quotes as I felt
that the `@` symbol is the least used symbol in questions and is also quite convenient to type even on mobile as it's
used for typing email addresses. Now I'll show you a few examples of valid comments in this language as that is (in my
opinion) the best way to learn about this.

<br>

> **NOTE** If you're familiar with the Backus-Naur Form or the extended Backus-Naur form, please read the grammar
> defined in `src/transpiler/grammar.lark`, which contains this language's grammar in a modified version of EBNF instead
> of reading this wiki page. This wiki is intended for both types of people who have no background in programming and
> those who have a background in the same but not with EBNF.

<br>

## Valid Examples

#### 1) Declaring the subject

To declare a subject you can use the following:

```
Subject is physics
Subject = physics
sub = physics
sub: physics
```

But keep in mind that the Subject keywords (and others) are case-insensitive, i.e., the following would also work:

```
sUBjeCt : physics
sUB is physics
```

The symbols `=`, `:` and `is` are assignment operators in this format, there also exists `are` which would be valid for
declaring a subject too but grammatically wrong (as in English grammar not this language's grammar). Assignment
operators are also case-insensitive, so:

```
Subject IS physics
```

is valid too.

Another feature of this language is that subjects are keywords and hence they are not surrounded by `@` symbols, and
each subject has aliases:
| Physics | Chemistry | Mathematics |
|---------|-----------|-------------|
| physics | chemistry | mathematics |
| phys | chem | maths |
| phy | | math |

So using any of the aliases instead of the proper name is valid, i.e.:

```
Sub is Phy
```

That pretty much wraps it up for subjects while also covering a lot of the core ideas of this language so the next
sections will be shorter.

<br>

#### 2) Declaring the topic

Declaring the topic works exactly like subject declaration but instead of keywords, the topics are going to be strings (
strings are a collection of characters), strings can be declared in the following format:

```
@Hello, World! I'm a string@
```

So the language will interpret `Hello, World! I'm a string` as the contents of this string. With that information we can
now declare the topic as follows:

```
Topic is @XYZ topic in my favorite subject@
topic = @yet another topic@
topic: @how many topics are there@
```

With all the similar rules that apply to subject declaration applying here.

<br>

#### 3) Declaring the question

Question declaration can be done in the following formats:

```
Q) @The question inside a string@
Q. @Yet another question inside a string@
```

where `Q)` and `Q.` are again case insensitive.

<br>

#### 4) Declaring the options

Options can be declared in the following format:

```
Options are A) @first option@, B) @second option@, C) @third option@
```

Where the assignment operator `are` is again replaceable by `:` and `=` (even `is` but again that would be grammatically
wrong).

The comma `,` symbol can be replaced by a newline instead:

```
Options are
A) @First option@
B) @Second option@
C) @Third option@
D) @Fourth option@
```

Note that the newline between the assignment operator (in this case `are`) and the first option `A)` is optional. So,
this would be valid:

```
Options are A) @Fist option@
B) @Second option@
...
```

There is another feature that the options need not be ordered, i.e. the following would be valid:

```
Options:
B) @second option@
A) @first option@
```

One last thing is that instead of using the format `A)`, `B)`, ..., one can use `A.`, `B.` too. So:

```
Options = A. @First option@, B. @Second option@, D) @Fourth option@
C) @Third option
```

is also valid.

<br>

#### 5) Declaring the solutions

Declaring the solution also works similarly to declaring options:

```
Solutions are A, B
Solution is C
soln = A
solns: a, b
```

Where again any combination of the above rules is valid.

### A full example

```
Subject is physics
Topic is @XYZ topic in physics@

Q) @Why does X do Y when Z happens?@

Options are
A) @Because XYZ@
B) @Because XZY@
C) @Because ZXY@
D) @Because ZYX@

Solutions are A, C
```

# General Notes

- All of these declarations need not be in the order they are specified here and can be declared in any order you
  prefer.