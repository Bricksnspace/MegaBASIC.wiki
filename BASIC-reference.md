### Variables and assignment
Variables are eight character identifiers, starting with a letter:
```
a
val42
Longname
```
All names are case insensitive:
```
varname
VARname
VarName
VARNAME
```
refers all to same variable.

There are four variable type:
* numeric `A=12,34`
* string `A$="Hello!"`
* numeric array `A(2)=42`
* string array `A$(3)="Third string"
String variables contains any number of characters and is identified by dollar sign after variable name.

To assign a value to variable:

```
LET variable = <expr>
variable = <expr>
```
`LET` can be omitted.

### CONT
Continue execution after a `STOP` statement. If program was interrupted using Esc key can't resume execution.

### GOTO
Jumps to line.

```
220 GOTO 120
```

### INPUT
Accept data from user.
```
INPUT variable
```

```
200 PRINT "Value for A:"
210 INPUT a
```

### LIST
Print program listing on display.

```
LIST [start][,end]
```

If you specify a line number, LIST will print program lines starting at that number:

```
LIST 100
100 PRINT "Hello!"
110 FOR i=0 TO 100
120 PRINT i
130 NEXT i
...
```
You can also specify a second number, that limit listing up to that:
```
LIST 100,120
100 PRINT "Hello!"
110 FOR i=0 TO 100
120 PRINT i
```


### PRINT
Output characters and number to display. 

`PRINT <expr>;<expr>... e.g. PRINT "A=";a`

Use semicolon (;) to separate elements that goes on same line:

`PRINT "PI=";3.1415`

writes:

`PI=3.1415`

Use semicolon at end end of line to avoid cursor jumping on newline:

```
PRINT "PI=";
PRINT 3.1415
```

writes:

`PI=3.1415`

### REM
A comment. Line is ignored.

```
230 REM this is a comment. 
240 REM This line is ignored
```

### RUN
Executes a program.
```
RUN [lineNumber]
```
If you specify a line number, program starts running from that line.

To stop program, press 'Esc' key.

### STOP
Stop program execution.

```
100 PRINT "STOP here"
110 STOP
120 PRINT "Resume running"
```
To resume execution use command `CONT` from prompt.




IF <expr> THEN cmd e.g. IF a>10 THEN a = 0: GOTO 20
FOR variable = start TO end STEP step
NEXT variable
NEW
GOSUB lineNumber
RETURN
DIM variable(n1,n2...)
CLS
PAUSE milliseconds
POSITION x,y sets the cursor
PIN pinNum, value (0 = low, non-zero = high)
PINMODE pinNum, mode ( 0 = input, 1 = output)
LOAD (from internal EEPROM)
SAVE (to internal EEPROM) e.g. use SAVE + to set auto-run on boot flag
LOAD "filename", SAVE "filename, DIR, DELETE "filename" if using with external EEPROM.

"Pseudo-identifiers"

INKEY$ - returns (and eats) the last key pressed buffer (non-blocking). e.g. PRINT INKEY$
RND - random number betweeen 0 and 1. e.g. LET a = RND

Functions

LEN(string) e.g. PRINT LEN("Hello") -> 5
VAL(string) e.g. PRINT VAL("1+2")
INT(number) e.g. INT(1.5)-> 1
STR$(number) e.g. STR$(2) -> "2"
LEFT$(string,n)
RIGHT$(string,n)
MID$(string,start,n)
PINREAD(pin) - see Arduino digitalRead()
ANALOGRD(pin) - see Arduino analogRead()

