The client is the starting place for every function specified below. The previous page will help you get a client object set up!

## Properties

| Name | Type | Description|
|-|-|:-:|
| userId | int | The currently authorized user's id _(Not set if not authorized)_ |
| on | function | Register a callback to a specified event. |
| user | table | A table of functions for the current user. |
| group | table | A table of functions for the current user's groups. |
| game | table | A table of functions for the current user's games. |
| functions | table | A table of standard-purpose functions. |

## Client Methods List
### User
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
| getRoles| function | Returns a list of roles the specified group has. | ❌
| getUsers | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of all the specified group's members. | ❌
| getWall | function | Returns a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of all the specified group's wall messages. |❌
| getRoleId | function | Returns the raw roleId of the specified rank in a group. |❌

### Game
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
