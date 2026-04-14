Local Channels are generally limited to a certain scope (worlds) defined in `channels.yml`.<br/>
There are 6 bundled local channel types.

**IMPORTANT:**<br/>
In `channels.yml`, **ALL** local channels must contain a list of worlds they apply to.<br/>
Example:
```
  worlds:
    - "world1"
    - "world2"
```

## World Channel
**channels.yml**: `type: world`

**Description**<br/>
This is the most basic local channel type. Intended for use through standard channel resolution, not through direct membership. Messages will only be sent to players in worlds that the channel covers, in addition to admins.