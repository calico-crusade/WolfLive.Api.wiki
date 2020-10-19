# WolfLive.Api Events
Events are a way of the bot notifying you when things happen, such as receiving a message, or connection/disconnecting from Wolf.

There are a number of events supported by default, here is how you can set these events up:

```CSharp
using System;
using System.Threading.Tasks;
using WolfLive.Api;
using WolfLive.Api.Models;

namespace MyFirstBot 
{
    public class Program
    {
        public static Task Main(string[] args)
        {
            var client = new WolfClient();

            client.Messaging.OnMessage += Messaging_OnMessage;

            var loggedIn = await client.Login("email", "password");

            if (!loggedIn) 
            {
                Console.WriteLine("Failed to login!");
                return;
            }

            Console.WriteLine("Login successfull!");
            await Task.Delay(-1);
        }

        private static void Messaging_OnMessage(IWolfClient client, Message message)
        {
            //Do something with the message we just received
        }
    }
}
```

Here is a list of all of the events supported by WolfLive.Api so far. The "client" variable in this case, is an instance of IWolfClient
* `client.Messaging.OnMessage(IWolfClient client, Message message)` - Happens when the bot receives a message
* `client.Messaging.OnGroupMessage(IWolfClient client, Message message, GroupUser sender)` - Happens when the bot receives a group message. This is an extension of `OnMessage`.
* `client.Messaging.OnPrivateMessage(IWolfClient client, Message message, User sender)` - Happens when the bot receives a private message. This is an extension of `OnMessage`.
* `client.OnError(IWolfClient client, Exception ex)` - Happens when a handled exception is thrown within the bot.
* `client.OnConnected(IWolfClient client)` - Happens when the bot connects to WolfLive.Api
* `client.OnConnectionError(IWolfClient client, string error)` - Happens when the bot has a problem connecting to Wolf.Live
* `client.OnDisconnected(IWolfClient client, string reason)` - Happens when the bot disconnects from Wolf.Live
* `client.OnReconnected(IWolfClient client, int count)` - Happens when the bot reconnects automatically to Wolf.Live
* `client.Packeting.OnDataReceived(IWolfClient client, string event, SocketIOResponse response)` - Happens when a RAW packet is received.

You can also listen for custom events that happen:
```CSharp
client.On<EventTemplate>("event-name", Action<EventTemplate> action);
```
The above code listens for an event called "event-name" and then attempts to convert the resulting JSON to an instance of `EventTemplate` and then executes the `action` specified whenever the event happens.

You can also use task syntax for custom events as well:
```CSharp
var event = await client.On<EventTemplate>("event-name");
```
This will resolve when the client receives the specified event.

