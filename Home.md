# WolfLive.Api setup!
WolfLive.Api is a simple and extendable way to build Bots. The API has 2 packages (on nuget). The first, `WolfLive.Api` allows you to connect to Wolf and interact with the platform. The second, `WolfLive.Api.Commands`, gives an easy way to create commands and plugins to interact with Wolf. 

Setting up the connection to Wolf is relatively easy:

Install the WolfLive.Api nuget package in a .net app (either .net core or .net framework, both are supported)
```
PM> Install-Package WolfLive.Api
```

Then creat the connection using the following code: 

```CSharp
using System;
using System.Threading.Tasks;
using WolfLive.Api;

namespace MyFirstBot 
{
    public class Program
    {
        public static Task Main(string[] args)
        {
            var client = new WolfClient();

            var loggedIn = await client.Login("email", "password");

            if (!loggedIn) 
            {
                Console.WriteLine("Failed to login!");
                return;
            }

            Console.WriteLine("Login successfull!");
            await Task.Delay(-1);
        }
    }
}
```

The above example is pretty straight forward, but it doesn't actually _do_ anything. It just connects to wolf and attempts to login. To actually interact with Wolf we will need to use [Events](events) or [Commands](commands)