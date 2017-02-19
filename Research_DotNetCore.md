# .NET Core

.NET Core is a general purpose development platform maintained by Microsoft and the .NET community on GitHub. It is cross-platform, supporting Windows, macOS and Linux, and can be used in device, cloud, and embedded/IoT scenarios.

The following characteristics best define .NET Core:
* Flexible deployment: Can be included in your app or installed side-by-side user- or machine-wide.
* Cross-platform: Runs on Windows, macOS and Linux; can be ported to other OSes. The supported Operating Systems (OS), CPUs and application scenarios will grow over time, provided by Microsoft, other companies, and individuals.
* Command-line tools: All product scenarios can be exercised at the command-line.
* Compatible: .NET Core is compatible with .NET Framework, Xamarin and Mono, via the .NET Standard Library.
* Open source: The .NET Core platform is open source, using MIT and Apache 2 licenses. Documentation is licensed under CC-BY. .NET Core is a .NET Foundation project.
* Supported by Microsoft: .NET Core is supported by Microsoft, per .NET Core Support

## .NET Core and others

### WCF Core
Nowadays wcf core implements client side API only that is not suitable for our project.

### Entity Framework Core
EF Core can work with MSSQL Server, SQL Compact, SQLite data bases that is very pleasant for us.

### GUI
The only GUI that is **CORE** - UWP. Unfortunately UWP works only across windows based devices.

### RabbitMQ
Provides .net core client but the client doesn't support UWP.

### Classic .net Framework
* It is POSSIBLE to use .net core inside the classic .net framework.
* It is IMPOSSIBLE to use classic .net Framework inside the .net core.

### Others
Supported by .net core:
* NUnit
* NLog
* Autofac 

Not supported by .net core:
* Moq
* Unity

### Related Issues
* [.NET Core #13](https://github.com/CrazyCouple/TActive/issues/13)

### Links

* [.NET Foundation](https://dotnetfoundation.org/)
* [GitHub sources](https://github.com/dotnet/)
* [.NET Core API Reference](https://docs.microsoft.com/en-us/dotnet/core/api/index)
* [Download SDK](https://www.microsoft.com/net/core#windowsvs2015)
* [.NET Standard Library](https://docs.microsoft.com/en-US/dotnet/articles/standard/library)
* [Microsoft Virtual Academy - Introduction to .NET Core](https://mva.microsoft.com/en-US/training-courses/introduction-to-net-core-16764?l=DoVafl7yC_7606218965)

### Prototypes:
* [Core in Classic](https://github.com/CrazyCouple/Prototypes/tree/master/DotNetCore/CoreInClassic)
* [General](https://github.com/CrazyCouple/Prototypes/tree/master/DotNetCore/General)