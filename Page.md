# About
A page class is an object-oriented table that wraps Roblox's page cursor method.

# Methods
### .nextPage
Returns the next page in the object. This will increment the page number, so looping it will allow you to go through the whole page object.

**Arguments**
- (void)

**Returns**
- table
```lua
local nextPage = pages.nextPage();
p(nextPage) --> A formatted table
```

### .previousPage(void)
Returns the previous page in the object. This will decrement the page number, so looping it will allow you to get back to the start of the page object.

**Arguments**
- (void)

**Returns**
- table
```lua
local previous = pages.previousPage();
p(previous) --> A formatted table
```

### .getPage(void)
Returns the current page selected.

**Arguments**
- (void)

**Returns**
- table
```lua
local current = pages.getPage();
p(current) --> A formatted table
```
### .getPages
Returns all the pages you've loaded.

**Arguments**
- (void)

**Returns**
- table

**Sample code**
```lua
local allPages = pages.getPages();
p(allPages) --> A formatted table
```