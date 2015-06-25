# **Parse Module Docs** #

___Version 2.x.x___

##Jump to...
__[Setup & Usage](Home)__ | __[Users](#markdown-header-users)__ | __[Sessions](#markdown-header-sessions)__ | __[Objects](#markdown-header-objects)__ | __[Relations](#markdown-header-relations)__ | __[Files](#markdown-header-files)__ | __[Analytics](#markdown-header-analytics)__ | __[Installations](#markdown-header-installations)__ | __[Roles](#markdown-header-roles)__ | __[Cloud Code](#markdown-header-cloud-code)__ | __[Constants](#markdown-header-constants)__

 ***

# Tutorials #

[Setup and Analytics](http://www.develephant.net/?p=1553)

[User Signups and Logins](http://www.develephant.net/?p=1703)

[Managing Facebook Users](http://www.develephant.net/?p=1745)

[Linking a User Avatar](http://www.develephant.net/?p=1869)

***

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

```
#!lua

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

```
#!lua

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

```
#!lua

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

```
#!lua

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

```
#!lua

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

```
#!lua

local function onGetMe( event )
  if event.code == parse.EXPIRED then
    print( "Session expired.  Log in.")
  else
    print( "Hello", event.response.username )
  end
end

parse:getUser( onGetMe )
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

```
#!lua

local function onLoginUser( event )
  if not event.error then
    print( event.response.sessionToken )
  end
end

parse:onLoginUser( { ["username"] = "Chris", ["password"] = "strongpw" }, onLoginUser )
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

```
#!lua

local function onRequestPassword( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:requestPassword( "user@email.com", onRequestPassword )
```

[Parse.com REST API: Users](https://parse.com/docs/rest#users)

# Sessions

---

##:setSessionToken( sessionToken )

Set the Parse provided sessionToken for all future calls that require it.

_Returns:_ sessionToken

####sessionToken
__String__ required

A session token provided by Parse to apply to the user session.

***NOTE: The sessionToken is automatically set when you log a user in through Parse.***

_Examples:_

```
#!lua

parse:setSessionToken( sessionToken )
```

---

##:getSessionToken()

Returns the Parse sessionToken that is currently set.

_Returns:_ sessionToken

The session token provided by Parse.  Returns __nil__ if sessionToken is not set.  The sessionToken is automatically set when you log a user in with __:loginUser()__ or can be set with __:setSessionToken()__.

_Examples:_

```
#!lua

local sessionToken = parse:getSessionToken()
```

---

##:clearSessionToken()

Clears the Parse sessionToken that is currently set in the case that you need to supply a new one.

_Returns:_ *no return value*

Clears the internal session token provided by Parse.

__NOTE__: This does not clear or reset a user session with Parse, it only clears the sessionToken internally, in case you need to apply a new sessionToken. 

_Examples:_

```
#!lua

parse:clearSessionToken()
```

# Objects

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

```
#!lua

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

```
#!lua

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

```
#!lua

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

```
#!lua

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

```
#!lua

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

```
#!lua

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

```
#!lua

local function onUnlinkObject( event )
  if not event.error then
    print( event.response.updatedAt )
  end
end

parse:unlinkObject( "Contact", "contact-object-id", "photo", onUnlinkObject )
```

[Parse.com REST API: Objects](https://parse.com/docs/rest#objects)

# Relations #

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

```
#!lua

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

```
#!lua

local function onRemoveRelation( event )
  print( event.response.updatedAt )
end

local dataTbl = { { ["className"] = "Post", ["objectId"] = "postObjectId" } }

parse:removeRelation( parse.USER, "userObjectId", "posts", dataTbl, onRemoveRelation )
```

# Files #

##:uploadFile( fileMetaTable [, callback ] )

Upload a Text, Jpeg(jpg), or Png file.

_Returns:_ networkRequestId

####fileMetaTable
__Table__ required

A table with the following keys:

__filename__ (required): *The name of the file you want to upload, with extension.*

__baseDir__ (optional): *The directory to look for the file.  Defaults to system.TemporaryDirectory.*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.  You can track the file progress with the callback function.  See example below.*

_Examples:_

```
#!lua

local function onUpload( event )
  if event.name == "parseResponse" then --uploaded
    print( event.response.name, event.response.url )
  elseif event.name == "parseProgress" then --uploading
    print( event.bytesTransferred )
  end
end

parse:uploadFile( { ["filename"] = "photo.png", ["baseDir"] = system.DocumentsDirectory }, onUpload )
```
---

##:linkFile( objClass, objId, linkField, fileUriToLink, fileUriToLinkUrl [, callback ] )

Link a file resource to an object.

####objClass
__String__ required

*The name of the class that you want link the resource too.*

####objId
__String__ required

*The objectId of the class object you want to link the resource to.*

####linkField
__String__ required

*The property (col) in the objClass that holds the link.*

####fileUriToLink
__String__ required

*The Parse provided file resource uri.  Not the full url.  Currently only supports .txt, .jpeg, .jpg, .png file types.*

####fileUriToLinkUrl
__String__ required

*The full url to the file resource.*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```
#!lua

local function onLinkFile( event )
  if not event.error then
    print( event.response.updatedAt )
  end
end

parse:linkFile( parse.USER, "user-object-id", "avatar", "1234567890abcdef-photo.png", onLinkFile )
```
---

##:unlinkFile( objClass, objId, linkField [, callback ] )

Unlink a file resource from an object.

__NOTE: This does not delete the file from Parse.com, you must do that seperatly.__

####objClass
__String__ required

*The name of the class that you want unlink the resource from.*

####objId
__String__ required

*The objectId of the class object you want to unlink the resource from.*

####linkField
__String__ required

*The property (col) in the objClass that holds the link.*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```
#!lua

local function onUnlinkFile( event )
  if not event.error then
    print( event.response.updatedAt )
  end
end

parse:unlinkFile( "Contact", "contact-object-id", "photo", onUnlinkFile )
```

---

##:deleteFile( fileName, masterKey [, callback ] )

Delete a file resource.  REQUIRES PARSE MASTER KEY.

_Returns:_ networkRequestId

####fileName
__String__ required

*The Parse provided name of the file you want to delete.*

####masterKey
__String__ required

*The Parse __Master Key__ found in your app settings area.*
_MASTER KEY IS REQUIRED TO REMOVE FILES FROM THE REST API_

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```
#!lua

local function onDeleteFile( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:deleteFile( "1234567890abcdef-photo.png", "MASTER-KEY", onDeleteFile )
```

[Parse.com REST API: Files](https://parse.com/docs/rest#files)

# Analytics #

##:appOpened( [ callback ] )

Sends the built-in "AppOpened" event to Parse for Analytics.

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```
#!lua

local function onAppOpened( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:appOpened( onAppOpened )
```

---

##:logEvent( eventType , metaDataTable [, callback ] )

Sends a custom event to Parse for Analytics.  At least one "dimension" is required in the __metaDataTable__ parameter.

_Returns:_ networkRequestId

####eventType
__String__ required

*The name of the custom event you want to log.  IE: "Error"*

####metaDataTable
__Table__ required

*Table of additional meta data in name/value pairs.  IE: { ["source"] = "craigslist" }*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```
#!lua

local function onLogEvent( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:logEvent( "Error", { ["type"] = "login" }, onLogEvent )
```

[Parse.com REST API: Analytics](https://parse.com/docs/rest#analytics)

# Roles #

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

```
#!lua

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

```
#!lua

local function onGetRole( event )
  if not event.error then
    print( event.response.ACL["*"]["read"] )
  end
end

parse:getRole( "objectId", onGetRole )
```

 ***

# Client Push Notifications #

__NOTE:__ Parse.com push notifications are only supported on iOS in the REST API
__NOTE:__ "Client Push Enabled?" must be toggled on in settings of your Parse.com app
__TUTORIAL - setting up push notifications:__ http://www.ladeezfirstmedia.com/2013/08/01/tutorial-part-5-push-it-real-good-with-push-notifications-using-corona-sdk-and-parse-com/

##:sendPush( objDataTable [, _callback] )

####objDataTable
__Table__ required

*Table of push data*

_Examples:_

```
#!lua

local function onSendPush(event)
  if not event.error then
    print(event.response)
  end
end

local pushDataTable = {
  ["where"] = {["channels"] = "", ["deviceType"] = "ios", ["userId"] = "objectId"},
  ["data"] = {["alert"] = "Collect your FREE kick in the teeth"}
} 

parse:sendPush( pushDataTable, onSendPush )
```
---

# Installations #

###NOTE: Parse.com installations are only supported on iOS in the REST API###

##:createInstallation( objDataTable [, callback ] )

Create a new installation for push notifications.

_Returns:_ networkRequestId

####objDataTable
__Table__ required

*Table of installation data values* See [Parse Installations](https://parse.com/docs/rest#push).

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```
#!lua

local function onInstallation( event )
  if not event.error then
    print( event.response.value )
  end
end

local installationDataTable = {
  ["deviceType"] = "ios",
  ["deviceToken"] = "device-token",
  ["channels"] = { "" },
}

parse:createInstallation( installationDataTable, onInstallation )
```
---

##:updateInstallation( objId, objDataTable [, callback ] )

Updates an installation for push notifications.

####objId
__String__ required

*ObjectId of the installation you want to update.

####objDataTable
__Table__ required

*Table of installation data values* See [Parse Installations](https://parse.com/docs/rest#push).

_Returns:_ networkRequestId

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```
#!lua

local function onUpdateInstallation( event )
  if not event.error then
    print( event.response.value )
  end
end

local installationDataTable = {
  ["channels"] = { "aNewChannel" },
}

parse:updateInstallation( installationId, installationDataTable, onUpdateInstallation )
```

[Parse.com REST API: Analytics](https://parse.com/docs/rest#push)


# Cloud Code #

##:run( functionName [, functionParameters ] [, callback ] )

Calls a custom Parse Cloud Code function and returns the results.

_Returns:_ networkRequestId

####functionName
__String__ required

*The Cloud Code function name*

####functionParameters
__Table__ optional

*Table of parameters in name/value pairs to pass to the function*

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```
#!lua

local function onRun( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:run( "Hello", { ["name"] = "Chris" }, onRun )
```

[Parse.com REST API: Cloud Code](https://parse.com/docs/cloud_code_guide)


# Constants #

The constants are normally not needed in standard usage.  You can use them for comparisons in certain situations.

####GENERAL

* parse.NIL
* parse.ERROR
* parse.EXPIRED
* parse.TEXT
* parse.PNG
* parse.JPG

####ENDPOINTS

* parse.OBJECT 
* parse.USER 
* parse.LOGIN
* parse.ANALYTICS
* parse.INSTALLATION
* parse.CLOUD
* parse.FILE
* parse.ROLE

####CLASSES

* parse.USER_CLASS
* parse.ROLE_CLASS