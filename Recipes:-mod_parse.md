## Login user, upload avatar, and link:

_Make sure to create a `File` type column on your `User` class in Parse._

```lua
--== Standard Parse init
--== Use `app` and `rest` keys from Parse
parse:init("app-key", "rest-api-id")

--== For debugging (turn off in production!)
parse.showStatus = true

--== For id after login
local userId

--== File related props
local fileUri
local fileURL

--== Link the file to user
--== `avatar` column can be named anything. Set to `File` type on Parse.
local function linkFile()
  parse:linkFile(parse.USER, userId, "avatar", fileUri, fileUrl, function(e)
    if e.error then
      print('err', e.error, e.code)
    else
      if e.httpStatusCode == 200 then
        print('linked!')
      end
    end
  end)
end

--== Upload file
local function uploadFile()
  local function onUpload( e )
    if e.name == "parseResponse" then --uploaded

      --== Grab uploaded meta response
      fileUri = e.response.name
      fileURL = e.response.url

      --== Looks good, link file.
      linkFile()

    elseif e.name == "parseProgress" then --uploading...
      --print( e.bytesTransferred )
    end
  end
  
  --== Set up file meta
  local filemeta = { ["filename"] = "dev.png", ["baseDir"] = system.DocumentsDirectory }

  --== Upload file to Parse
  parse:uploadFile( filemeta, onUpload )
end

--== Login
parse:loginUser( { ["username"] = "", ["password"] = ""}, function(e)
  if not e.error then
    userId = e.response.objectId

    --== Looks good, start upload
    uploadFile();
  else
    print('could not log in')
  end
end )
```

**References**: [loginUser](https://github.com/develephant/mod_parse/wiki/Users#loginuser-objdatatable--callback--)
| [uploadFile](https://github.com/develephant/mod_parse/wiki/Files#uploadfile-filemetatable--callback--)
| [linkFile](https://github.com/develephant/mod_parse/wiki/Files#linkfile-objclass-objid-linkfield-fileuritolink-fileuritolinkurl--callback--)