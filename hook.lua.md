Implements a simpler version of hooks from Garry's Mod.

```Lua
hook.Add( event, name, func ) -- adds a hook to be called when the event runs
hook.Remove( event, name ) -- removes a hook by name
hook.Run( event, ... ) -- calls all the hooks of a given event. if any of the hook functions return true, it stops
```

#### Default Hooks:

Event | Description
----- | -----------
Think | Called every frame or every tick on a dedicated server