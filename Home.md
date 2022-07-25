This wiki is work in-progress, for now follow the steps below and use the javadoc provided with the mod sources to use the API.

In your mod initializer add:
```java
MapMarker myMapMarkerType = PinLib.createDynamicMapMarker(new Identifier("<MODID>", "myMapMarker"));
```
You could use `PinLib.createStaticMapMarker(...)` if you wish to create a static map marker (doesn't automatically update if the player destroys/renames the block).

To use your map marker, implement `MapMarkedBlock` in your `Block` class and override
method `getCustomMarker()` to return your custom map marker type (make sure to store it in a static field).