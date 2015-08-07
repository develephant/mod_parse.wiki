# Analytics #

##:appOpened( [ callback ] )

Sends the built-in "AppOpened" event to Parse for Analytics.

####callback
__Function__ optional

*The callback function.  If not provided the global callback will be used.*

_Examples:_

```lua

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

```lua

local function onLogEvent( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:logEvent( "Error", { ["type"] = "login" }, onLogEvent )
```

[Parse.com REST API: Analytics](https://parse.com/docs/rest#analytics)