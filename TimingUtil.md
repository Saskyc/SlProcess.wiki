# [**STILL IN PROCESS OF MAKING**](https://github.com/Saskyc/VeryEpicEventPlugin/wiki/Default-Page)
# Information
* `Type:` Class
* `Description:` [TimingUtil<T>](https://github.com/Saskyc/VeryEpicEventPlugin/blob/master/VeryEpicEventPlugin/Utilities/TimingUtil.cs) is used as abstract class that is used for pausing/resuming, playing/stopping wrappers for MEC. Wrappers that use this are: [Loop](https://github.com/Saskyc/VeryEpicEventPlugin/wiki/Default-Page), [Delayed](https://github.com/Saskyc/VeryEpicEventPlugin/wiki/Default-Page)
* `Additionally:` This is [abstract](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract) class.
* `Generic:` Everything that is [class](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/classes)

# Properties
### Times
* `Type:` [Cloak](https://github.com/Saskyc/VeryEpicEventPlugin/wiki/Default-Page)
* `Description:` This enum is later used in methods like [Delayed](https://github.com/Saskyc/VeryEpicEventPlugin/wiki/Default-Page) class to know if it should delay by seconds, minutes, hours etc. Month Year are not calculated by date *(and it's stupid to use, because server will 100% not run this long)*, but by hard coded time in seconds.
* `Additionally:` This is [virtual](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/virtual) property