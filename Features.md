Badgerlog has many features. This page serves as a list and description of each one.

***
## Annotation Features

* **Annotation based registering of NetworkTables entries**  
Annotating a field with `@Entry` marks it for collection at startup. This creates an associated `Publisher` or `Subscriber` for it. The entry is periodically updated, either updating the NetworkTables value from the field (publishing), or updating the field with the NetworkTables value (subscribing). Sendables are also supported, but they are separate from publishers and subscribers.

* **Annotation based entry configuration**   
There is an entire configuration system behind each `@Entry` annotation. This is achieved through the use of multiple annotations to mark fields with non-default config options. See [Configuration](https://github.com/team1306/badger-log/wiki/Configuration) for more.

* **Automatic registration of Mappings**  
Mappings can be created and registered automatically. This allows for user-defined mappings for any type. See [Customization](https://github.com/team1306/badger-log/wiki/Features#Customization) for more.

* **Extensible configuration system**   
Arbitrary configuration options can be created using `Configurable` and `ConfigHandler` classes. This allows for user-defined configuration options.

* **Annotation validation**    
An annotation processor is provided to ensure that all the requirements specified in [Annotation Requirements](https://github.com/team1306/badger-log/wiki#annotation-requirements) are satisfied

***
## Statically provided methods

* **Methods using NetworkTables entries**     
`SmartDashboard`'s methods have their uses. `Dashboard` contains methods for both putting and getting values from NetworkTables. `putValue` and `getValue` behave similar to the SmartDashboard equivalent, but supports the generic type, mapping, and configuration system provided by Badgerlog. `putSendable` is also provided for an easy switch from `SmartDashboard`, but field annotations are the recommended method for publishing a `Sendable`.

* **NetworkTables buttons**   
A `Trigger` instance bound to a NetworkTables boolean subscriber. This allows for scheduling of commands when a button is pressed on a dashboard.

***
## Customization

* **Custom Mappings**    
Mappings can be created for whatever type is desired. Create a field with the `Mapping` type, create an instance of the `Mapping` class and implement its methods. Then annotate the field with `@MappingType` and the mapping is ready to be used.