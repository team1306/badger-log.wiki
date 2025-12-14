# Custom Configuration

There are 2 different ways of configuring specific aspects of BadgerLog.

Mappings allow any type to be represented as a type on NetworkTables. It converts a value to a NetworkTables valid
value.
To create one, implement the `Mapping` class, and then register it with `Mappings.registerMapping`. Examples at
[BaseMappings](https://github.com/team1306/badger-log/blob/master/lib/src/main/java/badgerlog/conversion/internal/BaseMappings.java), [TransformMappings](https://github.com/team1306/badger-log/blob/master/lib/src/main/java/badgerlog/conversion/internal/TransformMappings.java), [UnitMappings](https://github.com/team1306/badger-log/blob/master/lib/src/main/java/badgerlog/conversion/internal/UnitMappings.java).

Custom annotation configuration is supported via the `ConfigHandler` system. 
This allows for the configuration to be modified in a consistent way. To use it, implement the `ConfigHandler` interface, and register it through `ConfigHandlerRegistry.registerHandler`.

All the per field configuration are implemented with this system, so examples can be found in the [annotations](https://github.com/team1306/badger-log/tree/master/lib/src/main/java/badgerlog/annotations) package.