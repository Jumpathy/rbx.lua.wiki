# About
The group table is a methods table of the [client](https://github.com/iiToxicity/rbx.lua/wiki/Client), it allows you to modify your groups, and view some of their statistics or other details.

**Example**
```lua
local success,response = client.group.shout(123456,"hello world!");
```

# Authorized Methods

### shout(groupId,message)

| Name | Type |
|-|-|
| groupId | string/integer |
| message | string |

This function will shout to the specified group a specific message. It will return a success and response message. If it doesn't return a success, the response will contain the issue.

**Sample**
```lua
local success,response = client.group.shout(123456,"hello world");
```

**Returns**: boolean,table

----

### updateDescription(groupId,newDescription)

| Name | Type |
|-|-|
| groupId | string/integer |
| newDescription | string |

This function will update the description in your specified group. It will return a success and response message. If it doesn't return a success, the response will contain the issue.

**Sample**
```lua
local success,response = client.group.updateDescription(123456,"a fancy new group description");
```

**Returns**: boolean,table

----

### getJoinRequests(groupId)

| Name | Type |
|-|-|
| groupId | string/integer |

This function returns the current join requests in a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) format.

**Sample**
```lua
local joinRequests = client.group.getJoinRequests(123456);
if(joinRequests ~= nil) then 
    p(joinRequests.getPage());
end
```

**Returns**: [Page](https://github.com/iiToxicity/rbx.lua/wiki/Page)

----

### getAuditLogs(groupId)

| Name | Type |
|-|-|
| groupId | string/integer |

This function returns the current audit logs in a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) format.

**Sample**
```lua
local auditLogs = client.group.getAuditLogs(123456);
if(auditLogs ~= nil) then 
    p(auditLogs.getPage());
end
```

**Returns**: [Page](https://github.com/iiToxicity/rbx.lua/wiki/Page)

----

### declineJoinRequest(groupId,userId)

| Name | Type |
|-|-|
| groupId | string/integer |
| userId | string/integer |

This function will decline the specified user's join request. If the user does not exist, it will cancel out and return nothing.

**Sample**
```lua
local success,response = client.group.declineJoinRequest(123456,"ROBLOX");
```

**Returns**: boolean,table OR nil

----

### acceptJoinRequest(groupId,userId)

| Name | Type |
|-|-|
| groupId | string/integer |
| userId | string/integer |

This function will accept the specified user's join request. If the user does not exist, it will cancel out and return nothing.

**Sample**
```lua
local success,response = client.group.acceptJoinRequest(123456,"ROBLOX");
```

**Returns**: boolean,table OR nil

----

### exileUser(groupId,userId)

| Name | Type |
|-|-|
| groupId | string/integer |
| userId | string/integer |

This function will exile the specified user from the group. If the user does not exist, it will cancel out and return nothing.

**Sample**
```lua
local success,response = client.group.exileUser(123456,"ROBLOX");
```

**Returns**: boolean,table OR nil

----

### deleteWallPost(groupId,postId)

| Name | Type |
|-|-|
| groupId | string/integer |
| postId | string/integer |

This function will delete the specified post from the group wall. A post-id is fetched with the `.getWall` function.

**Sample**
```lua
local success,response = client.group.deleteWallPost(123456,"654321");
```

**Returns**: boolean,table

----

### deleteWallPostsByUser(groupId,userId)

| Name | Type |
|-|-|
| groupId | string/integer |
| userId | string/integer |

This function will delete all posts by the specified user from the group wall. If the user does not exist, it will cancel out and return nothing.

**Sample**
```lua
local success,response = client.group.deleteWallPostsByUser(123456,"ROBLOX");
```

**Returns**: boolean,table or NIL

----

### deleteWallPostsByUser(groupId,userId)

| Name | Type |
|-|-|
| groupId | string/integer |
| userId | string/integer |

This function will delete all posts by the specified user from the group wall. If the user does not exist, it will cancel out and return nothing.

**Sample**
```lua
local success,response = client.group.deleteWallPostsByUser(123456,"ROBLOX");
```

**Returns**: boolean,table or NIL

----

### rankUser(groupId,userId,rank)

| Name | Type |
|-|-|
| groupId | string/integer |
| userId | string/integer |
| rank | string/integer |

This function ranks a user in the specified group to the desired rank. You do not need to get the RoleId, the system does it automatically.

**Sample**
```lua
local success, response = client.group.rankUser(123456,"ROBLOX",52); --> Ranks ROBLOX in a group with the ID "123456" to "52"
```

**Returns**: boolean,table or NIL

----

### payout(groupId,userId,amount)

| Name | Type |
|-|-|
| groupId | string/integer |
| userId | string/integer |
| rank | string/integer |

This function uses a one-time payout with group funds to pay the specified user the specified amount.

**Sample**
```lua
local success, response = client.group.payout(123456,"ROBLOX",1000); --> Pays ROBLOX 1000 robux if they're in group 123456 and that group has >= 1000 robux
```

**Returns**: boolean,table or NIL

----

### getSales(groupId)

| Name | Type |
|-|-|
| groupId | string/integer |

This function will return a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object with the group's sales.

**Sample**
```lua
local sales = client.group.getSales(123456); --> Gets the group's sales if authorized
```

**Returns**: [Page](https://github.com/iiToxicity/rbx.lua/wiki/Page) or nil

----

### getRobuxAmount(groupId)

| Name | Type |
|-|-|
| groupId | string/integer |

This function will return the amount of Robux the specified group has.

**Sample**
```lua
local success,robux = client.group.getRobuxAmount(123456);
```

**Returns**: boolean,integer or nil

----

# Non-authorized methods

### getUsers(groupId)

| Name | Type |
|-|-|
| groupId | string/integer |

This function will return all the roles in a specified group in a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) format.

**Sample**
```lua
local users = client.group.getUsers(123456);
p(users.getPage());
```

**Returns**: [Page](https://github.com/iiToxicity/rbx.lua/wiki/Page)

----

### getWall(groupId)

| Name | Type |
|-|-|
| groupId | string/integer |

This function will return all the messages in a specified group in a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) format.

**Sample**
```lua
local wall = client.group.getWall(123456);
p(wall.getPage());
```

**Returns**: [Page](https://github.com/iiToxicity/rbx.lua/wiki/Page)

----

### getRoleId(groupId,rank)

| Name | Type |
|-|-|
| groupId | string/integer |
| rank | string/integer |

This function will return the internal role id for a specified rank in a group,

**Sample**
```lua
local id = client.group.getRoleId(123456,1);
```

**Returns**: integer or NIL

----