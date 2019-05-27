### ASC(string)
Returns ASCII code for first char in "string"
```
PRINT ASC("Hello")
72
```


### ANALOGRD(pin)
Read analog value from pin.
```
PRINT ANALOGRD(15)
534
```
Read analog value from pin A1 (15 in Arduino Uno).  
See analogRead() in Arduino Reference.

### INT(number)
Returns the integer part of a number.
```
PRINT INT(1.5)
1
```

### LEFT$(string,n)
Returns first n character from "string".
```
PRINT LEFT$("Hello!",3)
Hel
```

### LEN(string)
Return character count in "string":
```
PRINT LEN("HELLO!")
6
```

### MID$(string,start,n)
Returns n characters from "string" starting from `start`.
```
PRINT MID$("Hello!",3,2)
ll
```

### PINREAD(pin)
Return logical value of an Arduino pin as number: 1 for high, 0 for low.
```
PRINT PINREAD(12)
1
```
See digitalRead() in Arduino Reference.

### RIGHT$(string,n)
Returns last n characters from "string".
```
PRINT RIGHT$("Hello!",3)
lo!
```

### STR$(number)
Convert number to string.
```
PRINT STR$(23)+"AA"
23AA
```

### VAL(string)
Evaluate "string" as numeric expression and return result.
```
PRINT VAL("3*5-2")
13
```
You can use any numeric function in string.

