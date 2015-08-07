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

```lua

local function onRun( event )
  if not event.error then
    print( event.response.value )
  end
end

parse:run( "Hello", { ["name"] = "Chris" }, onRun )
```

[Parse.com REST API: Cloud Code](https://parse.com/docs/cloud_code_guide)