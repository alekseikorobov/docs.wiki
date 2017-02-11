# auto build .sln project

## Nuget package download run
### where bat:
```bat
"NuGet.exe" install "\packages.config"  -OutputDirectory "\packages" -ConfigFile "NuGet.Config"  -NoCache
```

### where NuGet.Config:
```xml

<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
  <add key="nuget.org1" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
  <add key="nuget.org" value="https://www.nuget.org/api/v2/curated-feeds/microsoftdotnet/"/>
</packageSources>
  <disabledPackageSources>
    <add key="Microsoft and .NET" value="true" />
  </disabledPackageSources>
  <packageRestore>
    <add key="enabled" value="True" />
    <add key="automatic" value="True" />
  </packageRestore>
  <bindingRedirects>
    <add key="skip" value="False" />
  </bindingRedirects>
  <activePackageSource>
    <add key="nuget.org" value="https://www.nuget.org/api/v2/curated-feeds/microsoftdotnet/"/>
  </activePackageSource>
</configuration>
```

### Exaple package config

```xml
<?xml version="1.0" encoding="utf-8"?>
<packages>
  <package id="NLog" version="4.4.2" targetFramework="net45" />
</packages>
```

## Build run

```bat
"C:\Program Files (x86)\MSBuild\14.0\Bin\MSBuild.exe" "project.sln"
```