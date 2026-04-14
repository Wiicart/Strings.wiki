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

## WorldChannel
**channels.yml**: `type: world`