# Call
```csharp
// set int array color
JsonObject jo = new JsonObject();
int[] color = new int[4];
color[0] = 0;
color[1] = 255;
color[2] = 0;
jo.SetArray("color",color);
```