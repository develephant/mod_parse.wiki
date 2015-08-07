__NOTE:__ Parse.com push notifications are only supported on iOS in the REST API
__NOTE:__ "Client Push Enabled?" must be toggled on in settings of your Parse.com app
__TUTORIAL - setting up push notifications:__ http://www.ladeezfirstmedia.com/2013/08/01/tutorial-part-5-push-it-real-good-with-push-notifications-using-corona-sdk-and-parse-com/

##:sendPush( objDataTable [, _callback] )

####objDataTable
__Table__ required

*Table of push data*

_Examples:_

```lua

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