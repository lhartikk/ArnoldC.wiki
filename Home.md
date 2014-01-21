ArnoldC is an imperative programming language where the basic keywords are replaced with quotes from different  Schwarzenegger movies. Parsing is done with [Parboiled](https://github.com/sirthias/parboiled) and [ASM](http://asm.ow2.org/) is used to generate the Java bytecode

## Main method
Every ArnoldC program must have a main method. The form is:
```
IT'S SHOWTIME
[statements]
YOU HAVE BEEN TERMINATED
```
The simplest possible ArnoldC program that does nothing


```
IT'S SHOWTIME
YOU HAVE BEEN TERMINATED
```

## Statements

###Printing
The statement `TALK TO THE HAND` is used to print string or variables.
Printing a string
```
TALK TO THE HAND "tipetipe tip tap"
```
Printing a variable
```
TALK TO THE HAND myvar
```

###Declaring variables
The only variable type in ArnoldC is a 16bit signed integer. A value must be given to the variable when it is declared.
```
HEY CHRISTMAS TREE variablename
YOU SET US UP initialvalue
```
The "macros" `@I LIED` and `@NO PROBLEMO` correspond to the values 0 and 1

Initialising two variables with the values of 0 and 1
```
HEY CHRISTMAS TREE varFalse
YOU SET US UP @I LIED
HEY CHRISTMAS TREE varTrue
YOU SET US UP @NO PROBLEMO
```

###Assigning variables
Variable assignment is done using the pattern
```
GET TO THE CHOPPER myvar
HERE IS MY INVITATION firstOperand
[operations]
ENOUGH TALK
```
The `HERE IS MY INVITATION` sets a value on the top of the stack. The rest of the operations always apply to the current value of the stack which is finally assigned to the `myvar` variable.

####Arithmetic operations
Plus
```
GET UP operand
```
Minus
```
GET DOWN operand
```
Multiplication
```
YOU'RE FIRED operand
```
Division
```
HE HAD TO SPLIT operand
```

All the arithmetic operations have the same precedence.

**Example** `a = (4 + b) * 2`

```
GET TO THE CHOPPER a
HERE IS MY INVITATION 4
GET UP b
YOU'RE FIRED 2
ENOUGH TALK
```

####Logical operations

True statements result the value of 1 and false statements the value of 0.

Equal to
```
YOU ARE NOT YOU YOU ARE ME operand
```
Greater than
```
LET OF SOME STEAM BENNET operand
```
Or
```
CONSIDER THAT A DIVORCE operand
```
And
```
KNOCK KNOCK operand
```

**Example** `a = ( b + 5 ) > c`
```
GET TO THE CHOPPER a
HERE IS MY INVITATION b
GET UP 5
LET OF SOME STEAM BENNET c
ENOUGH TALK
```
**Example** `a = (b || c) && d`
```
GET TO THE CHOPPER a
HERE IS MY INVITATION b
CONSIDER THAT A DIVORCE c
KNOCK KNOCK d
ENOUGH TALK 