In your start-up logic, set Konfiggy's **EnvironmentTagStrategy** property to the **ConfigFileTagStrategy** implementation.

```csharp
Konfiggy.EnvironmentTagStrategy = new ConfigFileTagStrategy();
```

You need to create a Konfiggy section in your app/web.config file.
```csharp
<configSections>
    <section name ="konfiggy" type="Konfiggy.Core.Config.ConfigSection, Konfiggy"/>
</configSections>
<konfiggy>
    <environmentTag value="Dev" />
</konfiggy>
```

Use Konfiggy (will in this case look for an entry in app settings named "Dev.MySetting")
```
IKonfiggy konfiggy = new Konfiggy(); // or get IKonfiggy instance via DI
string value = konfiggy.GetAppSetting("MySetting");
```

Yes, with this method you'd still need to change the environment tag value in the app/web.config for different deploys, but at least it's just one place to edit instead of all over the config file. 