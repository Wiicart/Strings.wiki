Strings works to be compatible with as many other plugins as possible, with specific support for:
* [Vault](#vault)
* [LuckPerms](#luckperms)
* [PlaceholderAPI](#placeholderapi)
* [DiscordSRV](#discordsrv)

## [Vault](https://www.spigotmc.org/resources/vault.34315/)
Strings automatically uses Vault systems whenever Vault is detected. No action is needed on your part.

## [LuckPerms](https://luckperms.net/)
Strings applies LuckPerms prefixes, suffixes, groups, etc. where possible. This is configurable in `channels.yml`.<br/>
**Note:** In order for Strings to work properly with LuckPerms, [Vault](#vault) must be installed.

## [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
Strings supports PlaceholderAPI placeholders in various places. Refer to configuration files for details.<br/>
PlaceholderAPI use is configurable in `config.yml`
```
placeholder-api: true
```

## [DiscordSRV](https://modrinth.com/plugin/discordsrv)
Strings is compatible with DiscordSRV.<br/>
**Note:** Set `UseModernPaperChatEvent: true` in DiscordSRV's `config.yml`