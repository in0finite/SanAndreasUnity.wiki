# RCON Support

Add these settings in `config.user.json` before running the server to enable RCON :

```
{
  "RCON_enabled": true,
  "RCON_password": "super_secret_password",
  "RCON_port": 25575
}
```

## How to connect?

+ You can use most RCON clients.
+ SA:U implements a TCP-based RCON server.
+ A Minecraft / CS:GO / TF2 RCON client should do.

If you want to connect programatically, these clients have been tested:
+ **NodeJS** : https://www.npmjs.com/package/rcon

Implemented with this:
+ **C#** : https://github.com/undbsd/rcon-dotnet