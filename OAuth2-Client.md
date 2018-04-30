## Connecting:
```
DiscordClient client = new DiscordClient();
TokenResponse token = client.GetAccessToken("clientId", "clientSecret", "accessCode", "redirectUri");
```

## Guild Manager:
```
// Guild Manager example:
IDiscordGuildManager manager = new GuildManager();
GuildMembers members = manager.GetMembers(token, "guildId", 1000);
GuildRoles roles = manager.GetRoles(token, "guildId");
GuildRole role = manager.GetRole(roles, "Trial");

bool added = manager.AddUserToRole(token, "guildId", "userId", "roleId");
bool removed = manager.RemoveRoleFromUser(token, "guildId", "userId", "roleId");
```