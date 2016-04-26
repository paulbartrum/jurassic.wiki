It is very common in JavaScript to create "property bags", objects with an arbitrary set of properties, like this:
```javascript
var segment = {
  type: "Feature",
  properties: {},
  geometry: {
    type: "LineString",
    coordinates: [
      [ -37.3, 121.5 ],
      [ -38.1, 122.6 ]
    ]
  }
}
```

Here's the equivalent C# code to create the same object:
```c#
var segment = engine.Object.Construct();
segment["type"] = "Feature";
segment["properties"] = engine.Object.Construct();
var geometry = engine.Object.Construct();
geometry["type"] = "LineString";
geometry["coordinates"] = engine.Array.Construct(
  engine.Array.New(new object[] { -37.3, 121.5 }),
  engine.Array.New(new object[] { -38.1, 122.6 })
);
segment["geometry"] = geometry;
// segment can now be set as a global variable, or passed to a function.
```

Next tutorial: [[Using the console API]]