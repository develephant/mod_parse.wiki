##:createRelation( objClass, objId, objField, objDataTable [, callback ] )

Create a relationship between objects.

####objClass
__String__ required

*The name of the class that you want to attach the relation to.*

####objId
__String__ required

*The objectId of the class object you want to attach the relation to.*

####objField
__String__ required

*The property (col) in the objClass that holds the realtions.*

####objDataTable
__Table__ required

*Table array of object ids to relate to in the format { ["className"] = "ClassName", ["objectId"] = "objectId" }*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onAddRelation( event )
  print( event.response.updatedAt )
end

local dataTbl = { { ["className"] = "Post", ["objectId"] = "postObjectId" } }

parse:createRelation( parse.USER, "userObjectId", "posts", dataTbl, onAddRelation )
```

---

##:removeRelation( objClass, objId, objField, objDataTable [, callback ] )

Remove a relationship between objects.

_Returns:_ networkRequestId

####objClass
__String__ required

*The name of the class that you want to un-attach the relation from.*

####objId
__String__ required

*The objectId of the class object you want to un-attach the relation from.*

####objField
__String__ required

*The property (col) in the objClass that holds the realtions.*

####objDataTable
__Table__ required

*Table array of object ids to un-relate from in the format { ["className"] = "ClassName", ["objectId"] = "objectId" }*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

local function onRemoveRelation( event )
  print( event.response.updatedAt )
end

local dataTbl = { { ["className"] = "Post", ["objectId"] = "postObjectId" } }

parse:removeRelation( parse.USER, "userObjectId", "posts", dataTbl, onRemoveRelation )
```