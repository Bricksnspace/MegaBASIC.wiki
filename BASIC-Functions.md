### LEN(string)
Return character count in "string":
```
PRINT LEN("HELLO!")
6
```
### VAL(string)
Evaluate "string" as numeric expression and return result.
```
PRINT VAL("3*5-2")
13
```
You can use any numeric function in string.

### INT(number)
Returns the integer part of a number.
```
PRINT INT(1.5)
1
```

### STR$(number)
Convert number to string.
```
PRINT STR$(23)+"AA"
23AA
```

### LEFT$(string,n)
Returns first n character from "string".
```
PRINT LEFT$("Hello!",3)
Hel
```

### RIGHT$(string,n)
Returns last n characters from "string".
```
PRINT RIGHT$("Hello!",3)
lo!
```

### MID$(string,start,n)
Returns n characters from "string" starting from `start`.
```
PRINT MID$("Hello!",3,2)
ll
```

PINREAD(pin) - see Arduino digitalRead()
ANALOGRD(pin) - see Arduino analogRead()