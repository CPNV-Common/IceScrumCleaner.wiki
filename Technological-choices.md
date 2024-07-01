---
## Web Client

There are many web clients available for net. Microsoft offers several versions:

* WebClient - now deprecated
* HttpClient - the recommended version

### Bibliography

* [Dotnet Web Client](https://learn.microsoft.com/en-us/dotnet/api/system.net.webclient?view=net-8.0)
* [Dotnet Http Client](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient?view=net-8.0)

---
## Settings file

Outsourcing application parameters requires careful consideration. There's the dotnet standard, but I also have to take into account the need to adapt to the constraints of the github CI/CD/CD that will be used in this project.

The obvious thing to do is to externalize the parameters to a file, so that there's no trace of this type of information either in my code or in my repository. On the other hand, should I use environment variables or variables specific to my project?

I'm wondering about this for CI/CD/CD, but also for Docker, which will be the execution environment for my application. 

### Bibliography

* [ConfigurationManager - with a console app](https://learn.microsoft.com/en-us/troubleshoot/developer/visualstudio/csharp/language-compilers/store-custom-information-config-file)
* [ConfigurationManagerClass](https://learn.microsoft.com/en-us/dotnet/api/system.configuration.configurationmanager?view=net-8.0)
* [Using .env in .NET](https://dusted.codes/dotenv-in-dotnet)
* [System.Configuration.dll missing](https://learn.microsoft.com/en-us/answers/questions/438990/system-configuration-reference-missing-in-visual-s)
* [How to add reference](https://stackoverflow.com/questions/4431034/configurationmanager-not-found)
* [Nuget and System.Configuration](https://www.nuget.org/packages/System.Configuration.ConfigurationManager/)
* [How to read application settings](https://learn.microsoft.com/en-us/dotnet/framework/configure-apps/read-app-settings)

---
## Serialization

