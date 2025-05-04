Collection of examples for Badgerlog

## Example 1
    @Entry(EntryType.Publisher)
    private static double motorPosition = 0;
This example shows a basic use-case of a publisher bound to a double field. In this case the containing class is `Robot` and is published under the table of `Robot` and key of `motorPosition`

## Example 2
    @Entry(EntryType.Subscriber)
    @StructType(StructOptions.SUB_TABLE)
    private static Pose2d targetPosition = new Pose2d();
This example shows the use of a `StructType` configurable option that publishes the `Pose2d` as a collection of subtables. It uses the same containing class as the previous example, publishing under the key of `targetPosition`.

## Example 3
    @Entry(EntryType.Publisher)  
    @UnitConversion("Millimeter")  
    @Key("Utilities/Elevator Height")  
    private static Distance elevatorHeight = Inches.of(10);
This example shows the use of both the `Key` and `UnitConversion` configurable option. The `Key` option changes how the NetworkTable entry is created. The `UnitConversion` option changes the units on the measure to the specified type. This publishes under the `Utilities` table and `Elevator Height` key.

## Example 4
    @Entry(EntryType.Subscriber)
    @StructType(StructTypes.MAPPING)
    @UnitConversion(value = "Inch", converterId = "translation")
    @UnitConversion(value = "Rotation", converterId = "rotation")
    private static Pose2d newPosition = new Pose2d(1, 2, Rotation2d.k180deg);
This example shows a complex interaction of `UnitConversion`. Multiple UnitConversion annotations can exist on a field, and will be used if the correct ID is present. (Common IDs are "translation" for distance units and "rotation" for angle units). This is only necessary for `Mapping` entry options due to it being defined in the Mapping for complex interactions. 

In the case of a Pose2d (Transformation Mapping), there are multiple values that could have a unit on them, which include the Translation (distance) and Rotation (angle). The definitions of the converters are dependent on the Mapping, so check the mapping definition for non-default ones.

    
