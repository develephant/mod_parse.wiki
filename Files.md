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

```lua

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

```lua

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

```lua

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

```lua

local function onDeleteFile( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:deleteFile( "1234567890abcdef-photo.png", "MASTER-KEY", onDeleteFile )
```

[Parse.com REST API: Files](https://parse.com/docs/rest#files)