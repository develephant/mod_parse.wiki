# Users #

##:createUser( objDataTable [, callback ] )

Creates a new Parse User object with the table passed.

_Returns:_ networkRequestId

####objDataTable
__Table__ required

*Table with at least the username and password key/values*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onCreateUser( event )
  if not event.error then
    print( event.response.createdAt )
  end
end

local userDataTable = { ["username"] = "Chris", ["password"] = "strongpw" }
parse:createUser( userDataTable, onCreateUser )
```
---

##:updateUser( objId, objDataTable [, callback ] )

Updates a Parse User object with the table passed.

_Returns:_ networkRequestId

####objId
__String__ required

*The id of the User object that you want to update*

####objDataTable
__Table__ required

*Table of name / value pairs to update*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onUpdateUser( event )
  if not event.error then
    print( event.response.updatedAt )
  end
end

local dataTable = { ["password"] = "newpassword" }
parse:updateUser( "objectId", dataTable, onUpdateUser )
```

---

##:deleteUser( objId [, callback ] )

Deletes a Parse User object with the id passed.

####objId
__String__ required

*The id of the User object that you want to delete*

_Returns:_ networkRequestId

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onDeleteUser( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:deleteUser( "objectId", onDeleteUser )
```
---

##:getUser( objId [, callback ] )

Gets a Parse data object with the id passed.

_Returns:_ networkRequestId

####objId
__String__ required

*The id of the User object that you want to get*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onGetUser( event )
  if not event.error then
    print( event.response.username )
  end
end

parse:getUser( "objectId", onGetUser )
```

---

##:getUsers( queryTable [, callback ] )

Gets Parse data object(s) based on a [Parse query](https://parse.com/docs/rest#queries).

__NOTE: Event response is returned as a table array in response.results.__

_Returns:_ networkRequestId

####queryTable
__Table__ optional

*Parse compatiable query table.  If no query is provided then all results are returned.*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onGetUsers( event )
  if not event.error then
    print( #event.results )
    --OR
    print( #event.response.results )
  end
end

local queryTable = {
  ["where"] = { ["username"] = "Chris" },
  ["limit"] = 5
}
parse:getUsers( queryTable, onGetUsers )
```

---

##:getMe( [ callback ] )

Gets the currently logged in User object.

__NOTE: You can use this function to check the Users session status by comparing the event.code to the constant parse.EXPIRED.__ 

_Returns:_ networkRequestId

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onGetMe( event )
  if event.code == parse.EXPIRED then
    print( "Session expired.  Log in.")
  else
    print( "Hello", event.response.username )
  end
end

parse:getMe( onGetMe )
```

---

##:loginUser( objDataTable [, callback ] )

Log in a User and start a session.  This method supports the standard log-in credentials, where you must provide __username__ and __password__ key/values.  You can also use the Facebook / Twitter / anonymous format by passing only a __authData__ key/value.  See Parse's [docs on the subject here](https://www.parse.com/docs/rest#users-linking).

_Returns:_ networkRequestId

####objDataTable
__Table__ required

*Requires __username__ and __password__ keys if using standard log-in OR __authData__ if using Facebook/Twitter/anonymous log-in.*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onLoginUser( event )
  if not event.error then
    print( event.response.sessionToken )
  end
end

parse:loginUser( { ["username"] = "Chris", ["password"] = "strongpw" }, onLoginUser )
```

---

##:requestPassword( email [, callback ] )

Send out a password reset email.

_Returns:_ networkRequestId

####email
__String__ required

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onRequestPassword( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:requestPassword( "user@email.com", onRequestPassword )
```

[Parse.com REST API: Users](https://parse.com/docs/rest#users)