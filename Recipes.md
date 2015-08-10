## Login user, upload avatar, and link:

```lua

--== For id after login
local userId

--== File related props
local fileUri
local fileURL

--== Link the file to user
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
      print( e.response.name, e.response.url )
      fileUri = e.response.name
      fileURL = e.response.url
      linkFile()
    elseif e.name == "parseProgress" then --uploading...
      print( e.bytesTransferred )
    end
  end

  local filemeta = { ["filename"] = "dev.png", ["baseDir"] = system.DocumentsDirectory }
  parse:uploadFile( filemeta, onUpload )
end

--== Login
parse:loginUser( { ["username"] = "", ["password"] = ""}, function(e)
  if not e.error then
    userId = e.response.objectId
    uploadFile();
  else
    print('could not log in')
  end
end )
```

**References**: 

[loginUser](https://github.com/develephant/mod_parse/wiki/Users#loginuser-objdatatable--callback--)
| [uploadFile](https://github.com/develephant/mod_parse/wiki/Files#uploadfile-filemetatable--callback--)
| [linkFile](https://github.com/develephant/mod_parse/wiki/Files#linkfile-objclass-objid-linkfield-fileuritolink-fileuritolinkurl--callback--)