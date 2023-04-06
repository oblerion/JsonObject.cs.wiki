# Call
```csharp
// set JsonObject weapon
JsonObject jo = new JsonObject();
//create weapon
JsonObject j_weapon = new JosnObject();
j_weapon.SetString("name","canon");
j_weapon.SetString("type","weapon");
jo.SetObject("weapon",j_weapon);
jo.GetObject("weapon").Print();
```