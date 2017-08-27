Library for handling Blockland clients with Lua.

```Lua
--[[table]]  clients.GetAll() -- returns a table of all clients.
--[[client]] clients.GetByBLID(blid) -- returns the client with that blid, or nil
--[[client]] clients.GetByName(name) -- returns the client with that name, or nil

--[[string]] Client:GetName()
--[[number]] Client:GetBLID()
--[[void]]   Client:InstantRespawn()
--[[void]]   Client:Play2D( string profileName )
--[[void]]   Client:Play3D( string profileName, vector pos )
--[[void]]   Client:SetScore( number amount )
--[[void]]   Client:IncScore( number amount )
--[[void]]   Client:SendMessage( ... )
--[[void]]   Client:SendMessageCallback( string callback, ... )
```
#### Example:
```Lua
local client = clients.GetByName('John')

print(client:GetName()) -- John
print(client:GetBLID()) -- 1337
client:Play3D('AlarmSound', Vector(6, 2, 3))

for k, v in pairs( clients.GetAll() ) do
  if v == client then
    print(v:GetName()) -- John
    print(v:GetBLID()) -- 1337
    v:SendMessage('Hello, John!')
    v:SendMessage(TagString('Hello, %1!'), 'John')
  end
end
```