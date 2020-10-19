# WolfLive.Api Commands
To use commands within WolfLive.Api you will need to install the `WolfLive.Api.Commands` nuget package. This can be obtained using the following:
```
PM> Install-Package WolfLive.Api.Commands
```

To get started with a command, we need to create a simple command class

```CSharp
namespace MyFirstBot.Plugins
{
    public class MyBotCommands : WolfContext //This is important!
    {
        [Command("test")]
        public async Task TestCommand()
        {
            await this.Reply("Hello world!");
        }
    }
}
```

Then back in our Program.cs file, we need to make the bot aware of our command:

```CSharp
using System;
using System.Threading.Tasks;
using WolfLive.Api;
using WolfLive.Api.Commands;
using MyFirstBot.Plugins;

namespace MyFirstBot 
{
    public class Program
    {
        public static Task Main(string[] args)
        {
            var client = new WolfClient()
                .AddCommands(c => 
                {
                    c.WithPrefix("!")
                     .AddCommands<MyBotCommands>();
                });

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

Now if we go into a group with the bot and type "!test" the bot _should_ respond with "Hello World!". If it does, congrats! You've setup your first (of many) bot commands!

## Explaination
Each command method is signified by the `[Command("")]` attribute. This tells the bot what to look for in chat to trigger this command.

The `WolfContext` abstract class that we're inheriting from gives us access to a few helpful variables related to the group, user and message that was sent to trigger the command. This includes things like:
* `Client` which is the bot account that triggered this command.
* `Command` which contains information regarding the different aspects of the message that trigger this command (like the prefix used, the command, and what's left of the message)
* `Message` which contains original message sent by the user
* `User` which contains the sending user's information (like nickname, status, id, etc)
* `Group` which contains information about the group the message was sent in. If the message was PM'd to the bot, this will be null!
* `Capabilities` which is the user's role within the group, or just 'User' if it was sent in PM
* `Content` which is the message the client sent without the prefix or the command. Example: if the client sends "!test hello" and our prefix is "!" and the command is "test", then this field would just be "hello"
* `Prefix` which is the prefix the command was sent with. 

There are also a ton of extension methods that allow you to interact with Wolf attached to the `WolfContext` class. This includes sending and deleting messages, getting user and group information, etc. Most of these are also available on `IWolfClient` as well.

All command methods and command classes also support dependency injection. Which you can learn more about [here](injection)
