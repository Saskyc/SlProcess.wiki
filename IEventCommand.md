# Information [IEventCommand.cs](https://github.com/Saskyc/VeryEpicEventPlugin/blob/master/VeryEpicEventPlugin/Interfaces/IEventCommand.cs)
* `Type:` Interface
* `Description:` Interface used to implement your own custom commands to your event, which in some cases is better then registering a lot of commands on server. When player is executing command with `event <id> <args>` then args will be what you get alongside the player executing command. Index 0 is always going to be present, if not interface `IEventHelp` will be executed.

# Methods
### Execute
* `Returns:` [string](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/)
* `Arguments:` [Exiled.API.Features.Player](https://github.com/ExMod-Team/EXILED/blob/master/EXILED/Exiled.API/Features/Player.cs), [System.Collections.Generic.List<string>](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-10.0)
* `Description:` Method used when command is executed. `System.Collections.Generic.List<string>` index `0` is always present. String returned represents message received by admin of the server, additionally to this instead of having another out argument for bool, you return !messeage if command was falsely executed and without ! if sucsessfully.
* `Implementations:` [Bases.cs](https://github.com/Saskyc/VeryEpicEventPlugin/blob/master/VeryEpicEventPlugin/Events/Bases.cs)