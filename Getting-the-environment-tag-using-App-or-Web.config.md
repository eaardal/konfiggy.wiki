NOTE: This is for retrieving the **Environment Tag** from the app/web.config, not the appSetting/connectionString values. See the [Getting Started](https://github.com/eaardal/Konfiggy/wiki/Getting-started) page for an intro to the **Environment Tag**.

You need to create a Konfiggy section in your app/web.config file.
```csharp
<configSections>
    <section name ="konfiggy" type="Konfiggy.Core.Config.ConfigSection, Konfiggy"/>
</configSections>
<konfiggy>
    <environmentTag value="Dev" />
</konfiggy>
```

Usage:
```csharp
IKonfiggy konfiggy = new Konfiggy();
konfiggy.EnvironmentTagStrategy = new ConfigFileTagStrategy();
string value = konfiggy.GetAppSetting("MySetting");
```

Konfiggy will in this case look for an entry in app settings named "Dev.MySetting"

Yes, with this method you'd still need to change the environment tag value in the app/web.config for different deploys, but at least it's just one place to edit instead of all over the config file. 