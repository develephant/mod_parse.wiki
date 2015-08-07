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

```lua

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

```lua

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