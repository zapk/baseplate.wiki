Library for handling client/server commands and messages easily with Lua.

```Lua
--[[void]]  Client:SendCommand( string cmd, ... )
--[[void]]  BroadcastCommand( string cmd, ... )
--[[void]]  BroadcastMessage( ... )
--[[void]]  BroadcastMessageCallback( string callback, ... )
--[[void]]  commands.Register(name, callback) -- registers a slash command, see below for callback details
```
#### Example:
```Lua
local client = clients.GetByName('John')

client:SendCommand('MsgBoxOK', 'Hello', 'Just click "OK" please.') -- Sends a client command to the client.
client:SendMessage(colors.white .. 'This is white, ' .. client:GetName() .. '!') -- Sends a message to the client.

BroadcastMessageCallback('MsgAdminForce', colors.green .. 'Mr Queeba has become Super Admin (Auto)') -- Sends a message to all clients.

--adds /KillMe please
commands.Register('KillMe', function(client, args)
  if client:HasPlayer() and args[1] == "please" then
    client:GetPlayer():Kill()
    client:SendMessage(colors.white .. 'Since you asked nicely, ' .. colors.cyan .. client:GetName())
  end
end)
```