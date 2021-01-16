## Table of contents
- [Limitation of liability disclaimer](#limitation-of-liability-disclaimer)
- [What versions do support Classic Duels?](#supported-versions-of-classic-duels)
- [Players can't join through signs](#players-cant-join-through-signs)
- [Why I can't place game signs to another world?](#why-i-cant-place-game-signs-to-another-world)
- [What are scoreboard variables?](#scoreboard-variables)

### Limitation of liability disclaimer

**Classic Duels** plugin **SHOULD BE RUN** on a separate world when using it on<br> multi-mode servers like Factions, Survival, SkyBlock etc.

#### What Classic Duels modifies in the world:
- Visibility of players in the world
- Might not be compatible with other minigames (game behavior may broke)

#### Supported versions of Classic Duels
Supported versions are currently 1.9 - 1.16.5. If your plugin doesn't startup and<br>you don't have this version you're receiving this message:
```php
_   _           _                                                    _                _
 | \ | |   ___   | |_     ___   _   _   _ __    _ __     ___    _ __  | |_    ___    __| |
 |  \| |  / _ \  | __|   / __| | | | | | '_ \  | '_ \   / _ \  | '__| | __|  / _ \  / _` |
 | |\  | | (_) | | |_    \__ \ | |_| | | |_) | | |_) | | (_) | | |    | |_  |  __/ | (_| |
 |_| \_|  \___/   \__|   |___/  \__,_| | .__/  | .__/   \___/  |_|     \__|  \___|  \__,_|
                                       |_|     |_|
Your server version is not supported by Classic Duels!
Sadly, we must shut off. Maybe you consider changing your server version?
```

#### Players can't join through signs
This is a very common problem in every minigame plugin.<br><br>
It's **caused by spawn protection** feature in vanilla Minecraft.<br><br>
To disable this go to **server.properties** and change **spawn-protection** value to **0**.<br>

### Why I can't place game signs to another world?
This was a very common problem in Classic Duels and it has been fixed<br>in 1.0.3 update and now we are supporting multi-worlds so you can be<br> able to place signs to any world that you want.

#### Scoreboard variables
| Variable | Description | Requirements |
| :------: | :---------: | :----------: |
| %time% | Current arena timer (ex. 10 seconds<br> before start) | None |
| %duration% | Formatted current arena timer<br>(ex. 09:00 | None |
| %players% | Size of players in arena | None |
| %formatted_time% | Formatted above-mentioned<br>placeholder (ex. 0m10s) | None |
| %mapname% | Name of the map | None |
| %player_health% | Player's current health | None |
| %opponent% | Player's opponent | None |
| %opponent_health% | Opponent's health of player | None |
| %win_streak% | Player's current streak | None |
| %opponent_direction% | Opponent's direction as directional arrows | None |
| [All PlaceholderAPI<br>placeholders](https://www.spigotmc.org/wiki/placeholderapi-placeholders/) | Every placeholder supported by PAPI | [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) |
