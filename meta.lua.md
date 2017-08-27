Simple library for working with important meta tables (such as Client, Player, Vector).
#### Example:
```Lua
local clientMeta = FindMetaTable( "Client" )
function clientMeta:IsJohn()
  if self:GetName() == "John" then
  return "Yup."
  else
  return "Barely."
  end
end

local client = clients.GetByName('John')
print(client:IsJohn()) -- Yup.
```