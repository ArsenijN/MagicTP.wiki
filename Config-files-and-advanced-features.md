MagicTP have 2 types of settings: client-side and server-side.  
The server-side settings was hided from GUI by default, but can be enabled with `showExtendedConfigurables = true`.

The **`magictp-common.toml`** in **`\config\`** already have commentary, but I'll explain all of them in details!

***

1. **`showExtendedConfigurables`**

The **`showExtendedConfigurables`** stands for the own name - allow to show server-side settings in GUI.  
The settings will be changed only for instance's server, not the dedicated server.
Client-side, default: `false`

***

2. **`playerDisclosure`**

**`playerDisclosure`** allow to coordinates be shared between all player on server.  
Server-side, default: `true`

***

3. **`announceUnsupportedLocaleOnJoin`**

The message will appear once per join to the local/server world as notify about use of the unsupported locale  
Client-side, default: `true`

***

4. **`announceUnsupportedLocaleMagic`**

If you play on British English, you'll need to disable this to get rid of messages about unsupported locale. Because translations are the same, and some languages also have same "English", I'll not consider to include redundant files because of that setting.  
(Wait, I forgot what difference between `announceUnsupportedLocaleOnJoin` and `announceUnsupportedLocaleMagic`!)  
Client-side, default: `true`

***

5. **`teleportThreshold`**

Stays for itself, **teleport threshold** that means by default, if player was moved more than 10 BPT (Blocks Per Tick) (not including), the message will appear.  
The value can be set in range **`0.0 ~ 1.7976931348623157E308`**.  
Server-side, default: `10.0`

***

6. **`loggingThreshold`**

Also, as previous, stays for logging threshold.  
Client and server-sides, default: `10.0`

***

7. **`magicMessageGlobal`**

Also... Should magic teleportation messages be global (visible to all players).  
Server-side, default: false