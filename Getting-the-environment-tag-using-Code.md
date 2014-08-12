In your start-up logic, set Konfiggy's EnvironmentTagStrategy property to the **CodeTagStrategy** implementation.

You **must** set the EnvironmentTag property of the CodeTagStrategy!

```
Konfiggy.EnvironmentTagStrategy = new CodeTagStrategy { EnvironmentTag = "Dev" };
```

Use Konfiggy (will in this case look for an entry in app settings named "Dev.MySetting")
```
IKonfiggy konfiggy = new Konfiggy(); // or get IKonfiggy instance via DI
string value = konfiggy.GetAppSetting("MySetting");
```

##Conditional compilation

If you'd like to swap environment tag based on your current build configuration in visual studio, your best bet is to set this up with the CodeTagStrategy in your start-up logic, such as this:
```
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

Also consider this syntax (does the same thing)
```
var tagStrategy = new CodeTagStrategy();
SetTagToDebug(tagStrategy.EnvironmentTag);
SetTagToRelease(tagStrategy.EnvironmentTag);
Konfiggy.EnvironmentTagStrategy = tagStrategy;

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