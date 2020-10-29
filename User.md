# About
The user table is a methods table of the [client](https://github.com/iiToxicity/rbx.lua/wiki/Client).

**Example**
```lua
local success,response = client.user.setStatus("hello world!");
```

# Authorized Methods

### setStatus(message)

| Name | Type |
|-|-|
| message | string |

This function will set your profile's status to your specified message. This is separate from the description, which may be implemented at a later date as well as more 2FA functions. They may cause interference, so it'll be a quite hefty update.

**Sample**
```lua
local success,response = client.user.setStatus("hello world!");
```

**Returns**: boolean,table

---

### currentAuthenticated(void)

This function will get details on your currently authenticated user.

**Sample**
```lua
local currentlyAuthenticated = client.user.currentAuthenticated();
p(currentlyAuthenticated);
```

**Returns**: table

---

### blockUser(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will block the specified user from making communications with you.

**Sample**
```lua
local success,response = client.user.blockUser("ROBLOX");
```

**Returns**: boolean,table or NIL

---

### followUser(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will make you follow the specified user.

**Sample**
```lua
local success,response = client.user.followUser("ROBLOX");
```

**Returns**: boolean,table or NIL

---

### unfollowUser(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will make you unfollow the specified user.

**Sample**
```lua
local success,response = client.user.unfollowUser("ROBLOX");
```

**Returns**: boolean,table or NIL

---

### getOnlineFriends(void)

This function will return a table of the currently authenticated user's online friends.

**Sample**
```lua
local success,response = client.user.getOnlineFriends()
```

**Returns**: boolean,table or NIL

---

### sendFriendRequest(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will make you send a friend request to the specified user.

**Sample**
```lua
local success,response = client.user.sendFriendRequest("ROBLOX");
```

**Returns**: boolean,table or NIL

---

### acceptFriendRequest(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will accept the specified user's friend request if it's pending.

**Sample**
```lua
local success,response = client.user.acceptFriendRequest("ROBLOX");
```

**Returns**: boolean,table or NIL

---

### declineFriendRequest(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will decline the specified user's friend request if it's pending.

**Sample**
```lua
local success,response = client.user.declineFriendRequest("ROBLOX");
```

**Returns**: boolean,table or NIL

---

### declineAllFriendRequests(void)

This function will decline all pending friend requests for the authorized user.

**Sample**
```lua
local success,response = client.user.declineAllFriendRequests()
```

**Returns**: boolean,table or NIL

---

### getFriendRequestAmount(void)

This function will return the number of friend requests pending for the currently authorized user.

**Sample**
```lua
local success,response = client.user.getFriendRequestAmount();
if(success == true) then
    print(response) --> int
end
```

**Returns**: boolean,table or boolean,amount OR nil

---

### getFriendRequestList(void)

This function will return a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) object full of the authorized user's friend requests.

**Sample**
```lua
local friendRequests = client.user.getFriendRequestList();
p(friendRequests.getPage()) --> formatted table or a blank table
```

**Returns**: [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) or NIL

---

# Non-authorized methods

### getUser(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return a table of details for the specified user.

**Sample**
```lua
local info = client.user.getUser("ROBLOX");
print(info.name);
```

**Returns**: table or NIL

---

### getGroups(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return a table of groups the specified user is in as well as their rank in the group.

**Sample**
```lua
local success,groups = client.user.getGroups("ROBLOX");
if(success) then
    p(groups)
end
```

**Returns**: success,table or NIL

---

### getStatus(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return the specified user's status on their profile.

**Sample**
```lua
local status = client.user.getStatus("ROBLOX");
print(status)
```

**Returns**: string or NIL

---

### getDescription(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return the specified user's description on their profile.

**Sample**
```lua
local description = client.user.getDescription("ROBLOX");
print(description)
```

**Returns**: string or NIL

---

### getFriendsList(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return the specified user's friends list in a table.

**Sample**
```lua
local success,friends = client.user.getFriendsList("ROBLOX");
p(friends);
```

**Returns**: table or NIL

---

### getFollowersList(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return the specified user's followers in a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) format.

**Sample**
```lua
local followers = client.user.getFollowersList("ROBLOX");
p(followers.getPage()); --> giant formatted table (limited to 100 per page)
```

**Returns**: [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) or NIL

---

### getFollowingList(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return the users the specified user is following in a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) format.

**Sample**
```lua
local following = client.user.getFollowingList("builderman");
p(following.getPage()); --> giant formatted table (limited to 100 per page)
```

**Returns**: [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) or NIL

---

### getFollowerCount(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return the specified user's follower count.

**Sample**
```lua
local followerCount = client.user.getFollowerCount("builderman");
print(followerCount);
```

**Returns**: integer or NIL

---

### getFollowingCount(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return the number of people the specified user is following.

**Sample**
```lua
local followingCount = client.user.getFollowingCount("builderman");
print(followingCount);
```

**Returns**: integer or NIL

---

### getFriendsCount(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return the number of people the specified people have on their friend list.

**Sample**
```lua
local friendsCount = client.user.getFriendsCount("ReeseMcBlox");
print(friendsCount);
```

**Returns**: integer or NIL

---

### getPastNames(userId)

| Name | Type |
|-|-|
| userId | integer/string |

This function will return the past names of the specified user in a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) format.

**Sample**
```lua
local pastNames = client.user.getPastNames(85382088); --> Fierzaa's past names (bc they have like 500 lmao)
p(pastNames.getPage());
```

**Returns**: [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) or NIL

---

### searchUsernames(query)

| Name | Type |
|-|-|
| query | string |

This function will search roblox for usernames in a [page](https://github.com/iiToxicity/rbx.lua/wiki/Page) format.

**Sample**
```lua
local names = client.user.searchUsernames("roblox");
p(names.getPage());
```

**Returns**: [page](https://github.com/iiToxicity/rbx.lua/wiki/Page)or NIL