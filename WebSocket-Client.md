## Connecting:
```
DiscordWebSocketClient client = new DiscordWebSocketClient();
DiscordGatewayBot bot = new DiscordGatewayBot("token");

bool connected = await bot.Connect(client);
```

## Adding Commands and Events:
```
if (connected)
{
   bot.AddCommand("!hi", "Hello!");
   bot.AddCommand("!ftw", "DiscordFlat FTW!");
   bot.ListenForCommands();

   // Events:
   client.OnPresenceUpdate(PresenceUpdated);
   client.OnGuildCreate(GuildCreated);
   client.OnGuildMemberAdd(GuildMemberAdded);
   client.OnGuildMemberRemove(GuildMemberRemoved);
   client.OnGuildMemberUpdate(GuildMemberUpdated);
   client.OnHeartbeat(HeartbeatAcknowledged);
   client.OnMessage(PostMessage);
}
```