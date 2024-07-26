## Variables

Variables are fundamental in any programming project. They serve various purposes, such as simplifying your code and conserving space. Variables are particularly vital when working with ModuleScripts. To define a variable in Lua, you use the following syntax:

```lua
local variableName = "Initial Value"
```

You can later modify this variable simply by assigning a new value to it:

```lua
variableName = "New Value"
```

For storing more complex data, you can use a table. Tables allow you to organize multiple pieces of related data under a single variable:

```lua
local complexVariable = {
    text = "example",
    level = 5,
}
```

You can access and manipulate the data within the table by referring to its keys:

```lua
print(complexVariable.text)  -- Output: example
print(complexVariable.level) -- Output: 5
```

You can combine string variables using the concatenation operator `..`. For example:

```lua
local test = "Test"
local combined = "Text" .. test
print(combined)  -- Output: TextTest
```

## If Statements

If statements are used to execute code based on certain conditions. When working with variables, an if statement allows you to check the value of a variable and perform actions accordingly. In Lua, you use `==` for comparison, as using a single `=` is reserved for assignment.

Here's an example of a basic if statement:

```lua
if variableName == "Test" then
    print("The condition is true.")
end
```

There are a lot of if conditional checks, below is a list of them and how you can use them
### For Numbers:

1. **Not Equal (`~=`)**
   ```lua
   -- Not equal
   if a ~= b then
       -- code to execute if a is not equal to b
   end
   ```
   - This condition evaluates to `true` if the value of `a` is not equal to the value of `b`.
   - Example: If `a` is `5` and `b` is `7`, then `a ~= b` is `true` because `5` is not equal to `7`.

2. **Equal To (`==`)**
   ```lua
   -- Equal to
   if a == b then
       -- code to execute if a is equal to b
   end
   ```
   - This condition evaluates to `true` if the value of `a` is equal to the value of `b`.
   - Example: If `a` is `10` and `b` is `10`, then `a == b` is `true` because both values are the same.

3. **Less Than (`<`)**
   ```lua
   -- Less than
   if a < b then
       -- code to execute if a is less than b
   end
   ```
   - This condition evaluates to `true` if the value of `a` is strictly less than the value of `b`.
   - Example: If `a` is `3` and `b` is `8`, then `a < b` is `true` because `3` is less than `8`.

4. **Greater Than (`>`)**
   ```lua
   -- Greater than
   if a > b then
       -- code to execute if a is greater than b
   end
   ```
   - This condition evaluates to `true` if the value of `a` is strictly greater than the value of `b`.
   - Example: If `a` is `15` and `b` is `10`, then `a > b` is `true` because `15` is greater than `10`.

5. **Less Than or Equal To (`<=`)**
   ```lua
   -- Less than or equal to
   if a <= b then
       -- code to execute if a is less than or equal to b
   end
   ```
   - This condition evaluates to `true` if the value of `a` is either less than or equal to the value of `b`.
   - Example: If `a` is `4` and `b` is `4`, or `a` is `3` and `b` is `4`, then `a <= b` is `true` in both cases.

6. **Greater Than or Equal To (`>=`)**
   ```lua
   -- Greater than or equal to
   if a >= b then
       -- code to execute if a is greater than or equal to b
   end
   ```
   - This condition evaluates to `true` if the value of `a` is either greater than or equal to the value of `b`.
   - Example: If `a` is `7` and `b` is `7`, or `a` is `8` and `b` is `7`, then `a >= b` is `true` in both cases.

### For Strings:

When comparing strings, Lua uses lexicographical order (similar to dictionary order) for relational comparisons. Here’s how it works:

1. **Not Equal (`~=`)**
   ```lua
   -- Not equal
   if a ~= b then
       -- code to execute if a is not equal to b
   end
   ```
   - This condition evaluates to `true` if the string `a` is not equal to the string `b`.
   - Example: If `a` is `"apple"` and `b` is `"banana"`, then `a ~= b` is `true` because `"apple"` is not the same as `"banana"`.

2. **Equal To (`==`)**
   ```lua
   -- Equal to
   if a == b then
       -- code to execute if a is equal to b
   end
   ```
   - This condition evaluates to `true` if the string `a` is exactly the same as the string `b`.
   - Example: If `a` is `"dog"` and `b` is `"dog"`, then `a == b` is `true` because both strings are identical.

3. **Less Than (`<`)**
   ```lua
   -- Less than
   if a < b then
       -- code to execute if a is less than b
   end
   ```
   - This condition evaluates to `true` if the string `a` is lexicographically less than the string `b`.
   - Example: If `a` is `"cat"` and `b` is `"dog"`, then `a < b` is `true` because `"cat"` comes before `"dog"` in alphabetical order.

4. **Greater Than (`>`)**
   ```lua
   -- Greater than
   if a > b then
       -- code to execute if a is greater than b
   end
   ```
   - This condition evaluates to `true` if the string `a` is lexicographically greater than the string `b`.
   - Example: If `a` is `"elephant"` and `b` is `"dog"`, then `a > b` is `true` because `"elephant"` comes after `"dog"` in alphabetical order.

5. **Less Than or Equal To (`<=`)**
   ```lua
   -- Less than or equal to
   if a <= b then
       -- code to execute if a is less than or equal to b
   end
   ```
   - This condition evaluates to `true` if the string `a` is either lexicographically less than or the same as the string `b`.
   - Example: If `a` is `"apple"` and `b` is `"banana"`, then `a <= b` is `true` because `"apple"` comes before `"banana"`.

6. **Greater Than or Equal To (`>=`)**
   ```lua
   -- Greater than or equal to
   if a >= b then
       -- code to execute if a is greater than or equal to b
   end
   ```
   - This condition evaluates to `true` if the string `a` is either lexicographically greater than or the same as the string `b`.
   - Example: If `a` is `"grape"` and `b` is `"banana"`, then `a >= b` is `true` because `"grape"` comes after `"banana"`.

Notice that most if statements will conclude with an `end` keyword. This signifies the end of the conditional block.

If statements can be expanded to include else and elseif clauses, providing more control over the flow of your program:

```lua
if variableName == "Test" then
    print("The condition is true.")
elseif variableName == "AnotherTest" then
    print("This is another true condition.")
else
    print("None of the conditions were met.")
end
```

## Functions

A function is a useful tool that allows you to encapsulate a block of code, making it reusable and organized. You define a function in Lua using the following syntax:

```lua
local function Test()
    print("This is a test function.")
end
```

You can call a function using its name:

```lua
Test()  -- Output: This is a test function.
```

Functions can also accept parameters, which allows you to pass data into the function:

```lua
local function Test(text)
    print(text)
end

local text = "Hello, world!"
Test(text)  -- Output: Hello, world!
```

### Returning Values from Functions

The `return` statement allows a function to send data back to the part of the code that called it. This is useful when you need a function to produce a result that other parts of your program can use.

Here's an example of a function that returns a value:

```lua
local function add(a, b)
    return a + b
end

local sum = add(5, 3)
print(sum)  -- Output: 8
```

You can return multiple values from a function as well:

```lua
local function divide(a, b)
    local quotient = a / b
    local remainder = a % b
    return quotient, remainder
end

local quotient , remainder = divide(10, 3)
print(q)  -- Output: 3.3333333333333
print(r)  -- Output: 1
```

This function takes two numbers, divides them, and returns both the quotient and the remainder.

## Object Functions

An object in Lua often has multiple attributes, some of which hold information. For example, many objects have a `.Name` attribute, which returns the name of the object. You can change this attribute in a script as follows:

```lua
Object.Name = "Text"
```

This code will alter the name of the object. Almost all attributes of an object can be modified similarly. You can also store these attribute values in variables:

```lua
local name = Object.Name
```

Handling events is slightly more complex but can be easily managed. A commonly used event is `Changed`:

```lua
local function divide(a, b)
    local quotient = a / b
    local remainder = a % b
    return quotient, remainder
end
object.Changed:connect(divide)
```

This code runs the `divide` function whenever the object changes. To save space, you can also define the function inline:

```lua
object.Changed:connect(function()
    local quotient = a / b
    local remainder = a % b
    return quotient, remainder
end)
```

Events can also handle variables, as shown in the following example:

```lua
local clickDetector = script.Parent

clickDetector.OnMouseClick:connect(function(player)
    print(player.Name)
end)
```

This code prints the name of the player who clicked it."

### Creating Tables

```lua
-- Creating an empty table
local myTable = {}

-- Creating a table with initial values
local myTable = {
    key1 = "value1",
    key2 = 2,
    key3 = true
}

-- Creating an array-like table
local arrayTable = {"value1", "value2", "value3"}
```

### Accessing Table Elements

```lua
-- Accessing elements by key
print(myTable.key1)       -- Output: value1
print(myTable["key2"])    -- Output: 2

-- Accessing elements in an array-like table
print(arrayTable[1])      -- Output: value1
print(arrayTable[2])      -- Output: value2
```

### Modifying Table Elements

```lua
-- Adding or updating elements
myTable.key4 = "new value"
myTable["key1"] = "updated value"

-- Modifying elements in an array-like table
arrayTable[1] = "new value1"
```

### Iterating Over Tables

```lua
-- Using pairs() for key-value pairs
for _, value in pairs(myTable) do
    print(value)
end

-- Using ipairs() for array-like tables
for index, value in ipairs(arrayTable) do
    print(index, value)
end
```

### Removing Table Elements

```lua
-- Removing elements by setting them to nil
myTable.key1 = nil
arrayTable[1] = nil
```

### Table Functions

```lua
-- Getting the length of an array-like table
print(#arrayTable)   -- Output: length of the table

-- Concatenating table elements (array-like)
local concatenatedString = table.concat(arrayTable, ", ")
print(concatenatedString)  -- Output: value1, value2, value3

-- Inserting and removing elements (array-like)
table.insert(arrayTable, "new value")
table.remove(arrayTable, 2)
```

### Nested Tables

```lua
-- Creating nested tables
local nestedTable = {
    innerTable = {
        key1 = "value1",
        key2 = 2
    }
}

-- Accessing nested table elements
print(nestedTable.innerTable.key1)  -- Output: value1
```

### Metatables and Metamethods

```lua
-- Setting a metatable
local myTable = {}
local metatable = {
    __index = function(table, key)
        return "default value"
    end
}
setmetatable(myTable, metatable)

-- Accessing an undefined key (triggers __index)
print(myTable.undefinedKey)  -- Output: default value
```

### Common Table Methods

```lua
-- Copying a table (shallow copy)
function shallowCopy(original)
    local copy = {}
    for key, value in pairs(original) do
        copy[key] = value
    end
    return copy
end

-- Merging two tables
function mergeTables(t1, t2)
    for key, value in pairs(t2) do
        t1[key] = value
    end
end
```