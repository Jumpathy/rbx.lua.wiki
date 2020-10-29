# About
The game table is a methods table of the [client](https://github.com/iiToxicity/rbx.lua/wiki/Client), it allows you to modify your games, and view certain statistics.

**Example**
```lua
local success,response = client.game.favorite(123456);
```

# Authorized Methods

### createDeveloperProduct(placeId,details)

| Name | Type |
|-|-|
| placeId | string/integer |
| details | table {name,price,description} |

This function will create a developer product in the specified game with your details. If it succeeds, it'll return the new product id.

**Sample**
```lua
local success,response = client.game.createDeveloperProduct(123456,{
    name = "a developer product",
    price = 50,
    description = "a magic description"
});

if(success) then
   print(response)
end
```

**Returns**: boolean,table or boolean,productId

----

### modifyDeveloperProduct(placeId,details)

| Name | Type |
|-|-|
| placeId | string/integer |
| details | table {name,price,description} |

This function will update a specified developer product allowing you to change its name, description, and price.

**Sample**
```lua
local success,response = client.game.modifyDeveloperProduct(123456,{
    productId = 90643953,
    name = "a developer product",
    price = 25,
    description = "now 50% off!"
});
```

**Returns**: boolean,table

----

### like(placeId)

| Name | Type |
|-|-|
| placeId | string/integer |

This function will make you like a specified game. You will have to have played the game at least once to be able to like it or else it'll throw an error on Roblox's behalf.

**Sample**
```lua
local success,response = client.game.like(123456);
```

**Returns**: boolean,table 

----

### dislike(placeId)

| Name | Type |
|-|-|
| placeId | string/integer |

This function will make you dislike a specified game. You will have to have played the game at least once to be able to dislike it or else it'll throw an error on Roblox's behalf.

**Sample**
```lua
local success,response = client.game.dislike(123456);
```

**Returns**: boolean,table 

----

### favorite(placeId)

| Name | Type |
|-|-|
| placeId | string/integer |

This function will make you favorite a specified game. You do not have to have played it to do that.

**Sample**
```lua
local success,response = client.game.favorite(123456);
```

**Returns**: boolean,table 

----

### unfavorite(placeId)

| Name | Type |
|-|-|
| placeId | string/integer |

This function will make you unfavorite a specified game. You do not have to have played it to do that.

**Sample**
```lua
local success,response = client.game.unfavorite(123456);
```

**Returns**: boolean,table 

----

# Non-authorized Methods

### getDetails(placeId)

| Name | Type |
|-|-|
| placeId | string/integer |

This function will get details for the specified game.

**Sample**
```lua
local details = client.game.getDetails(123456);
```

**Returns**: table or nil

----

### getUniverseId(placeId)

| Name | Type |
|-|-|
| placeId | string/integer |

This function will get the `universeId` for the specified game.

**Sample**
```lua
local id = client.game.getUniverseId(123456);
```

**Returns**: integer or nil

----

### getVotes(placeId)

| Name | Type |
|-|-|
| placeId | string/integer |

This function will get the specified game's likes and dislikes.

**Sample**
```lua
local votes = client.game.getVotes(123456);
```

**Returns**: table or nil

----

### getServers(placeId)

| Name | Type |
|-|-|
| placeId | string/integer |

This function will get the specified game's servers in a [page](https://github.com/iiToxicity/rbx.lua) format.

**Sample**
```lua
local servers = client.game.getServers(123456);
p(servers.getPage());
```

**Returns**: [Page](https://github.com/iiToxicity/rbx.lua) or nil

----

### getPrice(placeId)

| Name | Type |
|-|-|
| placeId | string/integer |

This function will return the price of a game in Robux if it has a cost, if it doesn't it'll return by default `0`.

**Sample**
```lua
local price = client.game.getPrice(123456);
```

**Returns**: integer or nil
