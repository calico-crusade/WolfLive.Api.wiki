# WolfLive.Api Commands
To use commands within WolfLive.Api you will need to install the `WolfLive.Api.Commands` nuget package. This can be obtained using the following:
```
PM> Install-Package WolfLive.Api.Commands
```

To get started with a command, we need to create a simple command class

```CSharp
using System;
using System.Threading.Tasks;
using WolfLive.Api;
using WolfLive.Api.Commands;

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

### Explaination
Each command method is signified by an attribute that inherits from `IMessageFilter`, the most common of which is `[Command("")]`, this tells the bot what to look for in chat to trigger this command. You can have one or more IMessageFilter attributes on a class, but _all_ of them have to pass for the command to be triggered. You also need at _least_ one of the attributes for the bot to trigger the command, however, if a Prefix is specified in the command builder, then the message will need to start with the prefix inorder to trigger the attributes.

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

## Filters
There are a collection of Attributes built into `WolfLive.Api.Commands` that allow you to filter messages that trigger commands. These include things like:
* `CommandAttribute` - This filters messages based on a specific command
* `GroupOnlyAttribute` - This filters messages to only allow group messages to trigger the command
* `PrivateOnlyAttribute` - This filters messages to only allow private messages to trigger the command
* `RoleAttribute` - This filters messages to only allow people of the given role (Admin / Mod / Owner) to trigger the command

All of these attributes implement the `IMessageFilter` interface and are checked against the message whenever the command is run. A command will only be allowed to execute if _all_ the given filters allow the message through. There is a helpful abstract class, `FilterAttribute`, that implements `IMessageFilter` that can be used gets rid of most of the boiler plating required to get custom filters to work correctly.

You can create custom filters as well, below is an example of a filter that only allows me (alec) to execute a command:
```CSharp
using System;
using System.Threading.Tasks;
using WolfLive.Api;
using WolfLive.Api.Commands;
using WolfLive.Api.Models;

namespace MyFirstBot
{
    public class AlecOnlyAttribute : FilterAttribute
    {
        public const string AlecsId = "43681734";

        public override Task<bool> Validate(IWolfClient client, CommandMessage message)
        {
            var (_, user) = message;

            return Task.FromResult(user.Id == AlecsId);
        }
    }
}
```

Then to use it, you can just attach it to the command in question:
```CSharp
using System;
using System.Threading.Tasks;
using WolfLive.Api;
using WolfLive.Api.Commands;

namespace MyFirstBot.Plugins
{
    public class MyBotCommands : WolfContext //This is important!
    {
        [Command("test"), AlecOnly]
        public async Task TestCommand()
        {
            await this.Reply("Hello world!");
        }
    }
}
```
Note: C# allows you to shorten the name of attributes automaticaly, so you can just leave off the "Attribute" from the name. 