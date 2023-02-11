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
  - if file not exist       (no crash, no log) -> void object
  - if input is void string (no crash, no log) -> void object
  - bad json syntax         (can't read some part of file/data) -> partial object