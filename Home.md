# <img src="https://github.com/team1306/badger-log/blob/master/badgerlog-logo-standalone.png" alt="Badgerlog Logo" width=75> Welcome to the Badgerlog Wiki!
Badgerlog is a modern, annotation-based NetworkTables utility.

## Installation

There are multiple steps in installation.

1. Add a new vendor dependency to a robot project. `https://raw.githubusercontent.com/team1306/badger-log/master/vendordep.json`
2. To enable annotation processing add `annotationProcessor 'com.github.team1306:badger-log:2025.1.4'` to dependencies in `build.gradle`

Annotation processing will ensure fields annotated with `@Entry`, any `Configurable` annotation or `@MappingType` match the requirements specified in [Annotation Requirements](TODO) 

## Documentation

The Javadoc can be found on [Jitpack](https://javadoc.jitpack.io/com/github/team1306/badger-log/master-SNAPSHOT/javadoc/)


