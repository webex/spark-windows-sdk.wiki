Since the Spark platform has disabled TLS1.0 as of March 16 2018 and the default TLS protocol of .NET Framework 4.5.2 is TLS1.0, the current sdk version(0.1.6) is not available.

Solutions:
1. In terms of next version, we will fix this issue by setting TLS version to be TLS1.1 and higher.
2. In terms of current version(0.1.6), you can set TLS version in your application. 

Code Example:
```
using System.Net;
ServicePointManager.SecurityProtocol = SecurityProtocolType.Tls12 | SecurityProtocolType.Tls11;
```