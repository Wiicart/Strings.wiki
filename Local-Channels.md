Local Channels are limited to a certain scope (worlds) defined in `channels.yml`.<br/>
There are 6 bundled local channel types. In addition to recipients discussed in each section, channel _monitors_ (/monitor <channel>), and those with permission (`strings.channels.<channel-name>.receive`) will receive messages. Please note that all local channels have [strict](strict-channels) variants.

**IMPORTANT:**<br/>
In `channels.yml`, **ALL** local channels must contain a list of worlds they apply to.<br/>
Example:
```
  worlds:
    - "world1"
    - "world2"
```

# Channel Types
* [World Channel](#world-channel)
* [Horizontal Proximity Channel](#horizontal-proximity-channel)
* [3D Proximity Channel](#3d-proximity-channel)
* [Strict Variants](#strict-channels)
<br/>
<br/>
<br/>

# Strict Channels
Each of the channel types discussed below have _strict_ variants available, which can be chosen by adding `_strict` to the end of their channel types in `channels.yml` (Example: `type: world_strict`).<br/>
**Since _strictness_ modifies behavior uniformly, only standard channels will be listed on this page.**
<br/>
<br/>
The main difference betwen strict channels and their counterparts has to do with channel members.<br/>
<br/>It's important to note that players **do not** have to be members of a channel to send and receive messages in the channel.
Players must specifically join a channel to be a member via `/channel join <channel>`.

### Standard Local Channels:
* When members send a message in the channel, the message will be sent to all players in scope, even if out of range or scope.
* Channel members receive all messages sent in the channel, even if they are out of range or scope.

### Strict Local Channels:
* Channel members are treated like any other player, so their message will be processed as it would with a non-member player.
* Channel members must be in scope and range to receive messages sent by other players.
* Players can still receive all messages sent in the channel by monitoring the channel `/channel monitor <channel>`.
* To send a message to all players in the channel, the message must be broadcast `/channel broadcast <channel> <message>`.
<br/>
<br/>
<br/>

## World Channel
**channels.yml**: `type: world`<br/>

**Description**<br/>
This is the most basic local channel type. Intended for use through standard channel resolution, not through direct membership. Messages will only be sent to players in worlds that the channel covers, and players who are members of the channel through command (`/channel join <channel>`).

<details>
<summary>Example entry in channels.yml</summary>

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
```
</details>
<br/>
<br/>
<br/>

## Horizontal Proximity Channel
**channels.yml**: `type: horizontal_proximity`<br/>
**Required configuration in channels.yml:** `distance: <Message_Proximity_Range>`

**Description**<br/>
This channel only send messages to players in a certain horizontal range from the sender. This differs from the 3D proximity channel, by disregarding height difference as part of distance. While the channel can be active in multiple worlds, the proximity calculation will only include those in the same world as the sender. 
<details>
<summary>Example entry in channels.yml</summary>

```
  proximity:
    format: "{prefix}{displayname}{suffix} &7» &f{message}"
    call-event: true
    filter-profanity: false
    block-urls: false
    cooldown: false
    type: horizontal_proximity
    worlds:
      - "world2"
    membership: default
    message-deletion: false
    priority: 10
    distance: 30
    symbol: "^"
    broadcast-format: "&8[&3World2&8] &f{message}"
```
</details>
<br/>
<br/>
<br/>

## 3D Proximity Channel
**channels.yml**: `type: proximity`<br/>
**Required configuration in channels.yml:** `distance: <Message_Proximity_Range>`

**Description**<br/>
This channel only send messages to players in a certain 3d range from the sender. This differs from the horizontal proximity channel, by considering height difference as part of distance. While the channel can be active in multiple worlds, the proximity calculation will only include those in the same world as the sender. 
<details>
<summary>Example entry in channels.yml</summary>

```
  proximity:
    format: "{prefix}{displayname}{suffix} &7» &f{message}"
    call-event: true
    filter-profanity: false
    block-urls: false
    cooldown: false
    type: proximity
    worlds:
      - "world2"
    membership: default
    message-deletion: false
    priority: 10
    distance: 30
    symbol: "^"
    broadcast-format: "&8[&3World2&8] &f{message}"
```
</details>

