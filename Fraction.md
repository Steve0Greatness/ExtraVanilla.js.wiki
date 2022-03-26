Fractions are saved as an object.

# Create Fraction
`new Fraction(numerator, denominator)`  
Creates a fraction from the 2 numbers.

# Parse
## Number to Fraction
`Fraction.toFraction(full number)`  
Returns a fraction with a numerator of the passed number, and a denominator of 1.
> Note: This can't turn a float into a fraction, unless you want a float as a numerator.

## String to Fraction
`Fraction.parse(string: "number 1/number 2")`  
Takes the passed string, and returns it as a fraction.
> Note: String **must** be formated like "[#1]/[#2]", anything else, and it will break.

# Math
## Divide
`Fraction.divide(Fraction #1, Fraction #2)`  
Divides the 2 fractions.

## Multiply
`Fraction.multiply(Fraction #1, Fraction #2)`  
Multiplies the 2 fractions.

## Add
`Fraction.add(Fraction #1, Fraction #2)`  
Adds the 2 fractions.

## Subtract
`Fraction.subtract(Fraction #1, Fraction #2)`  
Subtracts the 2 fractions.

# Type of Fraction
`Fraction.prototype.type`  
Returns the type of the fraction(proper or improper).

# Convert to...
## String
`Fraction.prototype.toString()`  
Returns a string that looks like "[#1]/[#2]"

## Number
`Fraction.prototype.toNumber(allow float*)`  
\* allow float is a boolean that if set to false will round the fraction.

Returns the number form of a fraction.