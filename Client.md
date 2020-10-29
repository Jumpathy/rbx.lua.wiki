The client is the starting place for every function specified below. Check out the [Installation](https://github.com/iiToxicity/rbx.lua/wiki/Installation) page to get the dependencies installed.

## Setup
### Start by requiring the main module.
```lua
local roblox = require("Roblox");
```
### Generate a client
```lua
local client = roblox.client();
```
### Register your events (if needed)
```lua
client:on("ready",function()
    print("ready");
end)
```
### Run the client to start it
**Arguments**
- Account cookie (string) or (void)

The account cookie can be found in your browser under "_.ROBLOSECURITY_", you'll have to google how to get your cookie though. I'd recommend not using your main account for this and creating an alternate account. If you don't provide a cookie when you run it, it'll just give you all the functions that don't require authorization.

```lua
client:run("COOKIE") 
```

**Example usage**
```lua
local roblox = require("rbx.lua");
local client = roblox.client();

client:on("ready",function()
    print("ready");
end)

client:run(".ROBLOSECURITY HERE");
```
## Client Properties

| Name | Type | Description|
|-|-|:-:|
| userId | int | The currently authorized user's id _(Not set if not authorized)_ |
| on | function | Register a callback to a specified event. |
| user | table | A table of functions for the current user. |
| group | table | A table of functions for the current user's groups. |
| game | table | A table of functions for the current user's games. |
| functions | table | A table of standard-purpose functions. |

## Client Methods
### Events
Events are set-up to have cause and effect actions, such as when a group is shouted to call a function with that shout. Currently, as of release events are not stable enough to have documentation and functionality. As of release, there are three events. The events system was inspired by [Discordia](https://github.com/SinisterRectus/Discordia/wiki/Events).

**Example Usage**
```lua
client:on("ready",function()
     print("loaded!");
end)
```

### ready
The ready event is called when your client is loaded, you cannot run any of the functions until your client is loaded.

**Arguments** 
- `Callback (function)`

**Calls function with**
- `(void)`

**Example Usage**
```lua
client:on("ready",function()
     print("loaded!");
end)
```

### wallPost
You can register a callback for when a post is made on a specified group wall. There is a ten-second delay to avoid rate-limiting.

**Arguments**
- `GroupId (int/string)`
- `Callback (function)`

**Example Usage**
```lua
client:on("wallPost",123456,function(post)
     p(post);
end)
```

**Calls function with**
- `Post (table)`

**Example response**
```json
{
  "id": 0,
  "poster": {
    "buildersClubMembershipType": "None",
    "userId": 0,
    "username": "string",
    "displayName": "string"
  },
  "body": "string",
  "created": "2020-10-26T11:59:44.632Z",
  "updated": "2020-10-26T11:59:44.632Z"
}
```

### shout
You can register a callback for when a shout is made on a specified group. There is a ten-second delay to avoid rate-limiting.

**Arguments**
- `GroupId (int/string) `
- `Callback (function)`

**Example**
```lua
client:on("shout",123456,function(shout)
     p(shout)
end)
```

**Calls function with**
- `Shout (table)`

**Example response**
```json
{
  "body": "string",
  "poster": {
    "buildersClubMembershipType": "None",
    "userId": 0,
    "username": "string",
    "displayName": "string"
  },
  "created": "2020-10-26T11:59:44.351Z",
  "updated": "2020-10-26T11:59:44.351Z"
}
```

### User
"User" is an internal function table generated when you initialize the client. This contains all of the functions below, but if you don't provide an account cookie when making the client it will not have the authorized functions.

|Method Name|Type|Description|Requires authorization| 
|----------|:-------------:|:-------------: | :-----:|
| currentAuthenticated | function | The currently authorized user's information. | ✔️ 
| setStatus| function | Set the status at the top of the authorized user's profile. | ✔️
| blockUser | function | Block the specified user from interacting with you. | ✔️
| followUser | function | Make the authorized user follow the specified user. | ✔️
| unfollowUser | function | Make the authorized user unfollow the specified user. | ✔️
| getOnlineFriends | function | Get a list of online friends for the specified user. | ✔️ 
| sendFriendRequest | function | Send a friend request to the specified user! | ✔️
| acceptFriendRequest | function | Accept a pending friend request for the specified user. | ✔️
| declineFriendRequest | function | Decline a pending friend request for the specified user. | ✔️
| declineAllFriendRequests | function | Decline all pending friend requests for the authorized user. | ✔️
| getFriendRequestAmount | function | Returns the number of pending friend requests the authorized user has. | ✔️
| getFriendRequestList | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of the authorized user's friend request list. | ✔️
| getUser | function | Get details on the specified user. | ❌
| getGroups | function | Get a list of groups the specified user is in. | ❌
| getStatus | function | Get the status of the specified user. | ❌
| getDescription | function | Get the description of the specified user. | ❌
| getFriendsList | function | Returns a list of friends the specified user has. | ❌ 
| getFollowersList | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of the specified user's followers. |❌ 
| getFollowingList | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object object full of the people the specified user is following. | ❌
| getFollowingCount | function | Returns the number of users the specified user is following. | ❌ 
| getFollowerCount| function | Returns the number of followers the specified user has. | ❌ 
| getFriendsCount | function | Returns the number of friends the specified user has. | ❌
| getPastNames | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of the past names the specified user has had. | ❌
| searchUsernames | function | Allows you to search Roblox for usernames | ❌
| isFriendsWith | function | Allows you to check if a user is friends with another user. | ❌

### Group
"Group" is an internal function table generated when you initialize the client. This contains all of the functions below, but if you don't provide an account cookie when making the client it will not have the authorized functions.

|Method Name|Type|Description|Requires authorization| 
|----------|:-------------:|:-------------: | :-----:|
| shout | function | Shouts a message to the group's wall. | ✔️
| updateDescription | function | Sets the group's description. | ✔️
| getJoinRequests | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of all the specified group's join requests. | ✔️
| getAuditLogs | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of all the specified group's audit logs. | ✔️
| declineJoinRequest | function | Declines a join request for the specified user. | ✔️ 
| acceptJoinRequest | function | Accepts a join request for the specified user. | ✔️
| exileUser | function | Exiles a specified user from the specified group. | ✔️
| deleteWallPost | function | Deletes a specified post on the specified group's wall. | ✔️
| deleteWallPostsByUser | function | Deletes all posts by a specified user in a specified group's wall. | ✔️
| rankUser | function | Ranks a specified user to your desired role. | ✔️
| getRoles| function | Returns a list of roles the specified group has. | ❌
| getUsers | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of all the specified group's members. | ❌
| getWall | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of all the specified group's wall messages. |❌
| getRoleId | function | Returns the raw roleId of the specified rank in a group. |❌

### Game
"Game" is an internal function table generated when you initialize the client. This contains all of the functions below, but if you don't provide an account cookie when making the client it will not have the authorized functions.

|Method Name|Type|Description|Requires authorization| 
|----------|:-------------:|:-------------: | :-----:|
| createDeveloperProduct | function | Creates a developer product for the specified game. | ✔️ 
| modifyDeveloperProduct| function | Modifies a specified developer product for the specified game. | ✔️ 
| like | function | Likes the specified game (if played). | ✔️ 
| dislike | function | Dislikes the specified game (if played). | ✔️  
| favorite | function | Favorites the specified game. | ✔️  
| unfavorite | function | Unfavorites the specified game. | ✔️  
| getDetails | function | Returns details for the specified game. | ❌
| getUniverseId | function | Returns the specified game's universeId. | ❌
| getVotes | function | Returns the specified game's likes/dislikes. | ❌ 
| getServers | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of all the specified game's servers. | ❌
| getPrice | function | Returns the price of the game if it costs anything. | ❌
