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
  - if file not exist       (no crash, no log)
  - if input is void string (no crash, no log) 
### error not support:
  - bad json syntax         (no crash, but can't read some part of file/data)