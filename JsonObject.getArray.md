# Call
```csharp
// return at list of int named array from file.json
JsonObject jo = new JsonObject("file.json");
List<int> l = jo.GetArray("array");
```