Collection of examples for Badgerlog

## Example 1
    @Entry(EntryType.Publisher)
    private static double motorPosition = 0;

## Example 2
    @Entry(EntryType.Subscriber)
    @StructType(StructOptions.SUB_TABLE)
    private static Pose2d targetPosition = new Pose2d();

## Example 3
    @Entry(EntryType.Publisher)  
    @UnitConversion("Millimeter")  
    @Key("Utilities/Elevator Height")  
    private static Distance elevatorHeight = Inches.of(10);


    
