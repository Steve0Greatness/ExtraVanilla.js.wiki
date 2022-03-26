# Range
`ArrayRange(start, end, increment)`  
Creates an array going from `start` to `end` incrementing `increment` every element.

# Object

## Object Keys
`JSON.keys(object)`  
Just an easier way to access `Object.keys(object)`.

## Object Values
`JSON.values(object)`  
Just an easier way to use `Object.values(object)`.

## Keys Are
`Object.keysare(object, keys: Array)` `JSON.keysare(object, keys: Array)` `Object.prototype.keysare(keys: Array)`  
Tells you if the keys are the keys defined in the `keys` array.

# Notifications
`Notify(body, title, icon, link to open*, vibrate**, time 'til closing***)`  
\* Opens this link upon clicking.
\*\* Boolean that controls if the notification makes the phone vibrate.  
\*\*\* Time to pass before the notification closes on it's own without the user doing anything.  

# Nil class
`new Nil(anything)`  
If it's a number, it returns `NaN`, if it's anything else, it returns `null` unless it's undefined, then it returns `undefined`.

You can also use `Fraction.null()`, `Fraction.undefined()`, and `Fraction.NaN()`.

# Type Of Variable
`Typeof(anything, differentiate floats and integers*, differentiate negative and positive**)`  
\* Instead of saying "number", it will say "float" or "integer"  
\*\* Adds a "-" to negative numbers
