# mod_parse 2.2.x

Read the most recent [release notes](Notes-on-2.2.x) to get an overview of the changes from the 2.1.x version.

**You need to [sign up for the free Parse.com service](https://parse.com) to use the module.**

### Downloads

[mod_parse .ZIP archive](https://github.com/develephant/mod_parse/zipball/master)

[mod_parse .TAR archive](https://github.com/develephant/mod_parse/tarball/master)

---

_Select a page link on the right to learn more about mod_parse._ :point_right:

---

**[Click here for a getting started tutorial](http://www.develephant.net/setup-and-analytics-using-the-corona-sdk-parse-module/).**

##Limitations

Android devices not fully implemented for push.  Coming soon.

##Usage

Make sure to include the "Internet" permission on Android in your build.settings:

```lua
--build.settings
settings = {
  androidPermissions = {
    "android.permission.INTERNET",
   },
}
```

To use the module you must first require it, then initialize it with your Parse information.

###Require the module:

```lua

local parse = require( "mod_parse" )

```

###Initialize
Pass your __Application ID__ and __REST API Key__ from your Parse account settings section:

```lua

parse:init( { appId = "PARSE_APP_ID", apiKey = "PARSE_API_KEY" } )
```

###Debug Flags

You can set the following flags after you initialize the Parse module for more debug help:

```lua
--== Init mod_parse...
parse:init({apiKey = "1234", appId = "somewhere"})
--== ...then set options
parse.showStatus = true|false -- outputs response info in the console
parse.showStatusHeaders = true|false -- outputs response headers in the console
parse.showAlert = true|false -- show a native pop-up with error and result codes
parse.showJSON = true|false -- output the raw JSON response in the console
```

> All debug flags default to **false**.

###The parseResponse Event

The parse module will broadcast a __parseResponse__ event anytime an action has completed, with details in the event.  You can listen for it by setting up an event listener on the parse modules __dispatcher__ property:

```lua

local function onParseResponse( event )
  if not event.error then
    print( event.response.value )
  else
    print( event.error )
  end
end
parse.dispatcher:addEventListener( "parseResponse", onParseResponse )
```
##Event Properties

A __parseResponse__ event has the following properties. A parseResponse is returned in any callback:

```lua
parse:getUser('userid', function( res )
  print( res.response.username, res.httpStatusCode )
end)
```

###.name
*The event name.  Returns "parseResponse" as the only event type.*
###.requestId
*Contains the original __networkRequestId__ that was generated when first calling a particular parse module method.  If you capture the initial networkRequestId and store it, you can use the requestId to filter incoming messages.*

```lua
local myNetworkRequestId
local function onParseResponse( event )
  if event.requestId == myNetworkRequestId then
    print( "Hey, it's me!" )
  end
end
parse.dispatcher:addEventListener( "parseResponse", onParseResponse )

myNetworkRequestId = parse:getMe()
```
###.requestType
*The type of the request ( login, users, etc )*
###.response
*The payload.  The response property contains a table of properties returned from Parse.com based on your request.  See the Parse.com [REST API documentation](https://www.parse.com/docs/rest#summary) for what the return payload looks like for each method type.*

```lua

local function onPlayer( event )
 print( event.response.score )
end
parse:getObject( "Player", "player-obj-id", onPlayer )
```

###.code
*Error code.  If there was no error, the code will be __nil__.*
###.error
*The error string.  If there was no error, it will be __nil__.*
###.results
*If a response contains multiple records, you can access them from the __response.results__ property, which is a table array of results.*

```lua
local results = evt.response.results
```

###.headers
*A table of headers sent back from Parse. Must enable headers option `parse.showStatusHeaders = true`*
###.networkError
*A Boolean value indicating if a network error took place.*
###.networkBytesTransferred
*The total payload size in bytes returned from Parse, including headers.*
###.httpStatusCode
*HTTP status. You can use this to check status codes from Parse.*

##Canceling Requests

While it's better to let the calls complete naturally and deal with any errors that come up, you can also cancel a request specifically, as long as you capture the initial __networkRequestId__.  For example:

```lua

local networkRequestId = parse:getUser( "a-user-id" )

--LATER...

--let's cancel
parse:cancelRequest( networkRequestId )
```

##Formatting Module Keys##

All keys in the data tables passed to the module are wrapped in brackets ( [ ] ).  This ensures that the keys will be recognized as strings, which is required by the Parse service.

Even if you're passing a variable as a key name, you need to wrap it in brackets.  Some examples:

```lua

--regular string
parse:logEvent( "Share", { ["screen"] = "splash" } )

--as a variable
local key = "screen"
parse:logEvent( "Share", { [key] = "splash" } )
```

__You do not need to put brackets around values.__  This is incorrect:

```lua

parse:logEvent( "Share", { ["screen"] = ["splash"] } ) -- INCORRECT
```

##Global Listener Override

You can override the global listener for any of the modules methods -- per call -- for more granule event handling.  Inspect this code as an example:

```lua
--global listener
local function onParseResponse( event )
  if not event.error and event.requestType == parse.LOGIN then
    print( event.reponse.sessionToken )
  end
end
parse.dispatcher:addEventListener( "parseResponse", onParseResponse )

--uses global listener
local requestId1 = parse:loginUser( loginData )

--uses overridden listener for this call
local function onLogIn( event )
  print( event.reponse.sessionToken )
end
local requestId2 = parse:loginUser( loginData, onLogIn )
```

__**NOTE: Any methods that provide an overridden listener will NOT trigger the global one for that call.**__
 