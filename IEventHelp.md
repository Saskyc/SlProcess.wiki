# Information [IEventHelp.cs](https://github.com/Saskyc/VeryEpicEventPlugin/blob/master/VeryEpicEventPlugin/Interfaces/IEventHelp.cs)
* `Type:` Interface
* `Description:` Interface used when command `event <id>` without any arguments is executed. When interface is not implemented, it will output to admin default message of `$"Event {slEvent.Name} of id {id}, does not implement help message"`.

# Methods
### HelpMessage
* `Returns:` [string](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/)
* `Arguments:` [Exiled.API.Features.Player](https://github.com/ExMod-Team/EXILED/blob/master/EXILED/Exiled.API/Features/Player.cs)
* `Description:` Method used when executing `event <id>`. Return message the player will receive (always return as sucsessfull, nothing with !)
* `Implementations:` [Bases.cs](https://github.com/Saskyc/VeryEpicEventPlugin/blob/master/VeryEpicEventPlugin/Events/Bases.cs)