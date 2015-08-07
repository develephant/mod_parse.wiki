##:createObject( objClass, objDataTable [, callback ] )

Creates a new Parse data object with the table passed.

_Returns:_ networkRequestId

####objClass
__String__ required

*The name of the class that you want to create*

####objDataTable
__Table__ optional

*Table of name / value pairs*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onCreateObject( event )
  if not event.error then
    print( event.response.createdAt )
  end
end

local dataTable = { ["score"] = 1200, ["cheatMode"] = false }
parse:createObject( "MyClass", dataTable, onCreateObject )
```

---

##:updateObject( objClass, objId, objDataTable [, callback ] )

Updates a Parse data object with the table passed.

_Returns:_ networkRequestId

####objClass
__String__ required

*The name of the class that you want to update*

####objId
__String__ required

*The id of the class that you want to update*

####objDataTable
__Table__ required

*Table of name / value pairs to update*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onUpdateObject( event )
  if not event.error then
    print( event.response.updatedAt )
  end
end

local dataTable = { ["score"] = 5200, ["cheatMode"] = true }
parse:updateObject( "MyClass", "objectId", dataTable, onUpdateObject )
```

---

##:deleteObject( objClass, objId [, callback ] )

Deletes a Parse data object with the id passed.

_Returns:_ networkRequestId

####objClass
__String__ required

*The name of the class that you want to delete*

####objId
__String__ required

*The id of the class that you want to delete*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onDeleteObject( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:deleteObject( "MyClass", "objectId", onDeleteObject )
```

---

##:getObject( objClass, objId [, callback ] )

Gets a Parse data object with the id passed.

_Returns:_ networkRequestId

####objClass
__String__ required

*The name of the class that you want to get*

####objId
__String__ required

*The id of the class that you want to get*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onGetObject( event )
  if not event.error then
    print( event.response.objectId )
  end
end

parse:getObject( "MyClass", "objectId", onGetObject )
```

---

##:getObjects( objClass, queryTable [, callback ] )

Gets Parse data object(s) based on a [Parse query](https://parse.com/docs/rest#queries).

__NOTE: Event response is returned as a table array in response.results.__

_Returns:_ networkRequestId

####objClass
__String__ required

*The name of the class that you want to get*

####queryTable
__Table__ optional

*Parse compatible query table.  If no query is provided then all results are returned.*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onGetObjects( event )
  if not event.error then
    print( #event.results )
    --OR
    print( #event.response.results )
  end
end

local queryTable = { 
  ["where"] = { ["score"] = { ["$lte"] = 2000 } }
}
parse:getObjects( "MyClass", queryTable, onGetObjects )
```

---

##:linkObject( objClass, objId, linkField, objTypeToLink, objIdToLink [, callback ] )

Link one object to another object.  See also [createRelation()](#markdown-header-relations) if adding multiple links.

####objClass
__String__ required

*The name of the class that you want to link the object too.*

####objId
__String__ required

*The objectId of the class object you want to link the object to.*

####linkField
__String__ required

*The property (col) in the objClass that holds the link.*

####objTypeToLink
__String__ required

*The object type of the link being added.*

####objIdToLink
__String__ required

*The object id of the link being added.*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onLinkObject( event )
  if not event.error then
    print( event.response.updatedAt )
  end
end

parse:linkObject( parse.USER, "user-object-id", "stats", "PlayerStat", "player-stat-object-id", onLinkFile )
```
---

##:unlinkObject( objClass, objId, linkField [, callback ] )

Unlink an object from another object.

####objClass
__String__ required

*The name of the class that contains the object link.*

####objId
__String__ required

*The objectId of the class object you want to unlink the object from.*

####linkField
__String__ required

*The property (col) in the objClass that holds the linked object.*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onUnlinkObject( event )
  if not event.error then
    print( event.response.updatedAt )
  end
end

parse:unlinkObject( "Contact", "contact-object-id", "photo", onUnlinkObject )
```

[Parse.com REST API: Objects](https://parse.com/docs/rest#objects)