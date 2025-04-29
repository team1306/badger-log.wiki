Badgerlog has many capabilities as a NetworkTables utility.

## Initial Setup
Follow the instructions in [Installation](https://github.com/team1306/badger-log/wiki#installation) 

There are 2 methods that need to be called at different points.

`Dashboard.initialize` must be called on robot startup (Usually `Robot.robotInit`)  
_Failure to configure the Dashboard will result in no entries being created, as well as no methods in `Dashboard` working._


`Dashboard.update` must be called periodically (Usually `Robot.robotPeriodic`)  
_Failure to run update periodically will result in NetworkTables entries not updating_

## Configuration Options
See [Configuration](https://github.com/team1306/badger-log/wiki/Configuration)

