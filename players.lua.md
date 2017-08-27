Library for handling Blockland players with Lua.

```Lua
--[[bool]]   Client:HasPlayer()
--[[player]] Client:GetPlayer()

--[[bool]]   Player:HasClient()
--[[client]] Player:GetClient()
--[[vector]] Player:GetPosition()
--[[void]]   Player:SetPosition( vector pos )
--[[vector]] Player:GetVelocity()
--[[void]]   Player:SetVelocity( vector vel )
--[[void]]   Player:Kill()
```
#### Example:
```Lua
local client = clients.GetByName('John')
local player = nil

if not client:HasPlayer() then return end
player = client:GetPlayer()

print( tostring( player:GetVelocity() ) ) -- 0 0 0
player:SetVelocity( Vector( 2, 4, 6 ) )
print( tostring( player:GetVelocity() ) ) -- 2 4 6

player:Kill()
```