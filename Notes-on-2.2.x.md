> The __mod_parse__ module follows the [semver](http://semver.org/) format.
> The module has been updated: __2.1.x -> 2.2.x__

There should no code-breaking changes, but some of the "debug" output has been adjusted, and some additional options added.  This may require you to add an additional setting to your code depending on what kind of debug output you're looking for.

There are also some changes in regards to the `results` key. See below for more information.

## Captain's Log

### Parse and Errors

A major refactor of handling the Parse API responses took place. Errors should be handled much better now. All Parse related errors contain an error string and code that comes from Parse.

```lua
parse:getObject('objectid', function( event )
  if not event.error then
    print(event.response.username)
  else
    print('error', e.error, e.code)
  end
end)
```

In the error part of the code above, the keys `error` and `code` will contain the error response from Parse. The `error` will contain a string message. The `code` will house an integer code that means _something_ to Parse.

### Response and Results

In previous versions of mod_parse if you made a call to Parse for a result set of some type -- a set of objects for instance -- the results would end up as a table array in the `response.results` key. There was also an additional key set on the root of the Parse response -- _with an entire copy of the result set_ -- in a key called `results`. This was meant to be a shortcut for `response.results`. The problem is that it doubles the `response` data consumed by the client.

From here forward the default mode will be to keep the `results` on the `response` object, like Parse sends it. But, if you'd rather have the `results` key on root, set `parse.resultsInResponse = false`. It's one or the other now.

```lua
parse:init({apiKey='1234', appId='somewhere'})

--== Move `results` key to the root Parse response
parse.resultsInResponse = false --default: true

--== getObjects returns a result set
parse:getObjects('Cats', {}, function(e) 
  if not e.error then
    --The cats are in:
    local cats = e.results
  else
    print(e.error, e.code)
  end
end)

--parse.resultsInResponse = true (its default mode)
--will put the cats collection inside the `response`:
local cats = e.response.results
```

#### Response Object

The response object that comes back from Parse (through the callback), after being filtered through mod_parse, contains additional keys that may be helpful in different programming projects. See the table below for what's accessible.

 Key | Purpose 
----:|---------
`.name` | Event name, always 'parseResponse'
`.requestType` | The type of Parse request (login, users, etc)
`.response` | The payload returned from Parse after processing.
`.error` | _**Only appears during an error**_. An error string.
`.code` | _**Only appears during an error**_. A Parse code int.
`.httpStatusCode` | The HTTP status code for the last call.
`.networkError` | If a network related error occurred. Boolean.
`.networkBytesTransferred` | The size of the response payload in bytes.
`.results` | Set **`resultsInResponse=false`**. The result set.
`.headers` | Set **`showStatusHeaders=true`**. Show response headers.




```lua
parse:getUser('objectid', function( res ) 
  if not res.networkError and not res.error then
    if res.httpStatusCode == 200 then
      print('payload size '.. res.networkBytesTransferred)
    end
  else
    print(res.error, res.code)
  end
end)
```

### Debug Output

One of the most useful tools to use when developing with **mod_parse** is the `parse.showStatus = true` option. 

> Make sure to set options after the `parse:init` method.

```lua
parse:init({apiKey='1234', appId='somewhere'})

parse.showStatus = true
```

Now you can work quicker by having your incoming data be output automatically in the console without building a callback for everything right away. **Be sure to remove, or comment this out before release**.

```lua
--You can leave out the callback and still see results in the terminal.
parse:getObject('Toys', 'objectid')
```

### parse.showStatus, parse.showStatusHeaders

If you'd like to see the response headers from Parse in the `showStatus` output as well, set the `showStatusHeaders = true`. Make sure `showStatus = true` is set as well.

```lua
parse:init({apiKey='1234', appId='somewhere'})
--== Dev helpers
parse.showStatus = true --default: false
parse.showStatusHeaders = true --default: false
```

### parse.showAlert

When you're testing on the phone it's nice to be able to debug. Set the `showAlert = true` option. You will receive error or success information through a pop up dialog box.

```lua
parse:init({apiKey='1234', appId='somewhere'})
--== Testing on device
parse.showAlert = true
```

### parse.showJSON

The mod_parse module makes sure the input from Parse is converted to a Lua table on receipt.  If you'd like to output the raw JSON being loaded set `showJSON = true`.

```lua
parse:init({apiKey='1234', appId='somewhere'})
--Dumps the raw JSON response
--from Parse in the terminal
parse.showJSON = true
```

_A great way to annoy yourself..._

```lua
parse:init({apiKey='1234', appId='somewhere'})
parse.showStatus = true
parse.showStatusHeaders = true
parse.showAlert = true
parse.showJSON = true
```