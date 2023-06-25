# Configure Error 

If you get any kind of error that's related to Configuration or Error Code `405` then you have to understand that the error is related to `Configuration`. 

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <location path="." inheritInChildApplications="false">
    <system.webServer>
	
	<modules>
	<remove name="WebDAVModule"/>
	</modules>
      <handlers>
	  <remove name="WebDAV"/>
        <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
      </handlers>
      <aspNetCore processPath="dotnet" arguments=".\TUSO.Api.dll" stdoutLogEnabled="false" stdoutLogFile=".\logs\stdout" hostingModel="inprocess" />
    </system.webServer>
  </location>
</configuration>
```


* Restart your Application and then your problem shall be solved
