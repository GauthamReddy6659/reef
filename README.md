# IEEE 754 Float Parser in Java

This Java program parses the raw bits of IEEE 754 single-precision (32-bit) floating-point numbers and displays:

- Sign bit
- Exponent (8 bits)
- Mantissa (23 bits)

## Example Output

```
Value      : -2.5
Raw Bits   : 11000000001000000000000000000000
Sign       : 1
Exponent   : 128
Mantissa   : 2097152
```

## Compile

```bash
javac src/FloatParser.java
```

## Run

```bash
java -cp src FloatParser
```
# reef
