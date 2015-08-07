##:setSessionToken( sessionToken )

Set the Parse provided sessionToken for all future calls that require it.

_Returns:_ sessionToken

####sessionToken
__String__ required

A session token provided by Parse to apply to the user session.

***NOTE: The sessionToken is automatically set when you log a user in through Parse.***

_Examples:_

```lua

parse:setSessionToken( sessionToken )
```

---

##:getSessionToken()

Returns the Parse sessionToken that is currently set.

_Returns:_ sessionToken

The session token provided by Parse.  Returns __nil__ if sessionToken is not set.  The sessionToken is automatically set when you log a user in with __:loginUser()__ or can be set with __:setSessionToken()__.

_Examples:_

```lua

local sessionToken = parse:getSessionToken()
```

---

##:clearSessionToken()

Clears the Parse sessionToken that is currently set in the case that you need to supply a new one.

_Returns:_ *no return value*

Clears the internal session token provided by Parse.

__NOTE__: This does not clear or reset a user session with Parse, it only clears the sessionToken internally, in case you need to apply a new sessionToken. 

_Examples:_

```lua

parse:clearSessionToken()
```