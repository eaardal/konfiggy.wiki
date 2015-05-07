In your start-up logic, set Konfiggy's EnvironmentTagStrategy property to the **CodeTagStrategy** implementation.

You must set the EnvironmentTag property of the CodeTagStrategy!

Usage:
```csharp
IKonfiggy konfiggy = new Konfiggy();
konfiggy.EnvironmentTagStrategy = new CodeTagStrategy { EnvironmentTag = "Dev" };
string value = konfiggy.GetAppSetting("MySetting");
```
Konfiggy will in this case look for an entry in app settings named "Dev.MySetting"

## Conditional compilation

If you'd like to swap environment tag based on your current build configuration in visual studio, your best bet is to set this up with the CodeTagStrategy in your start-up logic, such as this:
```csharp
var tagStrategy = new CodeTagStrategy();

#if Debug
    tagStrategy.EnvironmentTag = "Debug";
#endif

#if Test
    tagStrategy.EnvironmentTag = "Test";
#endif

#if Release
    tagStrategy.EnvironmentTag = "Release";
#endif

konfiggy.EnvironmentTagStrategy = tagStrategy;

```

Also consider this syntax (does the same thing as above)
```csharp

var tagStrategy = new CodeTagStrategy();
SetTagToDebug(tagStrategy.EnvironmentTag);
SetTagToRelease(tagStrategy.EnvironmentTag);

konfiggy.EnvironmentTagStrategy = tagStrategy;

[Conditional("Debug")]
private void SetTagToDebug(ref string environmentTag)
{
    environmentTag = "Debug";
}

[Conditional("Release")]
private void SetTagToRelease(ref string environmentTag)
{
    environmentTag = "Release";
}
```
For more info on setting this up in visual studio, see http://www.codeproject.com/Articles/451734/Visual-Studio-Use-Conditional-Compilation-to-Contr or google "Conditional compilation c#"