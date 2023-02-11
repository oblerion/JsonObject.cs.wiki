# Call
```csharp 
// load with file
JsonObject jo = new JsonObject("file.json");
```
or
```csharp
// load with string data
JsonObject jo = new JsonObject("{"x":0,"w":0.5}");
```
### error support:
  - if file not exist
  - if input is void string
### error not support:
  - bad json syntax 