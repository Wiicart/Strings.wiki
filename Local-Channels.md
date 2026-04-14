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
**channels.yml**: `type: world`<br/>

**Description**<br/>
This is the most basic local channel type. Intended for use through standard channel resolution, not through direct membership. Messages will only be sent to players in worlds that the channel covers, in addition to admins.

**Example entry in channels.yml**
<details>
```
  world2:
    format: "{prefix}{displayname}{suffix} &7» &f{message}"
    call-event: true
    filter-profanity: false
    block-urls: false
    cooldown: false
    type: world
    worlds:
      - "world2"
    membership: default
    message-deletion: false
    priority: 10
    symbol: "^"
    broadcast-format: "&8[&3World2&8] &f{message}"
`
</details>


## Horizontal Proximity Channel
**channels.yml**: `type: horizontal_proximity`<br/>
**Required configuration in channels.yml:** `distance: <Message_Proximity_Range>`

**Description**<br/>
This channel only send messages to players in a certain horizontal range from the sender. While the channel can be active in multiple worlds, the proximity calculation will only include those in the same world as the sender. Admins and monitors will receive all messages sent.
