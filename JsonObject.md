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
  - if file not exist or input is void string -> JsonObject.IsEmpty() true/false
  - bad json syntax         (can't read some part of file/data) -> partial object