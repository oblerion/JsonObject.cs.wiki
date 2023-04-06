# Call
```csharp
// set JsonObject weapon
JsonObject jo = new JsonObject();
jo.SetObject("weapon",new JsonObject("{"name":"canon","type":"weapon",}"));
jo.GetObject("weapon").Print();
```