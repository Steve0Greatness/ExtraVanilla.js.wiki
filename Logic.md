Logic gates.

All attributes should be boolean.

# XOR
`Logic.xor(boolean #1, boolean #2)`  
The XOR(exclusive or) gate only returns if one or the other is true, not both.
| Input #1 | Input #2 | Output |
|----------|----------|--------|
| False    | False    | False  |
| True     | False    | True   |
| False    | True     | True   |
| True     | True     | False  |

# NOR
The NOR gate only returns true if both are false.
| Input #1 | Input #2 | Output |
|----------|----------|--------|
| False    | False    | True   |
| True     | False    | False  |
| False    | True     | False  |
| True     | True     | False  |

# XNOR
The XNOR gate only returns true if both are true or both are false.
| Input #1 | Input #2 | Output |
|----------|----------|--------|
| False    | False    | True   |
| True     | False    | False  |
| False    | True     | False  |
| True     | True     | True   |

# NAND
The NAND gate only returns if it's neither, or one or the other.
| Input #1 | Input #2 | Output |
|----------|----------|--------|
| False    | False    | True   |
| True     | False    | True   |
| False    | True     | True   |
| True     | True     | False  |