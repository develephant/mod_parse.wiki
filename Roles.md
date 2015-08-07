##:createRole( objDataTable [, callback ] )

Creates a new Parse Role object with the table passed.

_Returns:_ networkRequestId

####objDataTable
__Table__ required

*Table with at least the name and ACL key/values*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onCreateRole( event )
  if not event.error then
    print( event.response.createdAt )
  end
end

local roleDataTable = { ["name"] = "Admins", ["ACL"] = { ["*"] = { ["read"] = true } } }
parse:createRole( roleDataTable, onCreateRole )
```

[Parse.com REST API: Roles](https://parse.com/docs/rest#roles)

---

##:getRole( objId [, callback ] )

Gets a Parse Role object with the id passed.

_Returns:_ networkRequestId

####objId
__String__ required

*The id of the Role object that you want to get*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onGetRole( event )
  if not event.error then
    print( event.response.ACL["*"]["read"] )
  end
end

parse:getRole( "objectId", onGetRole )
```