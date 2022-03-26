In Extra Vanilla, cookies is easier than ever!  
Using these command you can create/edit, get, delete, and check if there is a cookie.

# Get
`Cookie.getItem(name)`  
Get a cookie's value.

## Get all
`Cookie.getAll()`  
Get an object of all cookies.

# Set
`Cookie.setItem(name, value, max-age: Array; [Year, Month, Date])`  
Create/edit a cookie.  
max-age attribute must be an Array, formatted like [Year, Month, Date]: an example would be [1960, 4, 5].

# Has
`Cookie.hasItem(name)`  
Check if the client has a cookie.

# Delete
`Cookie.removeItem(name)`  
Deletes the specified cookie