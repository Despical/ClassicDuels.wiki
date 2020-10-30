## Table of contents
- [Maven Repository](#maven-repository)
- [API Events](#events)
- [Stats Storage](#stats-storage)
- [Manipulating player join/leave attempts](#manipulating-player-joinleave-attempts)

# Maven Repository
Maven repository usually contains latest releases, if not, please check in few days if<br> release is there.

##### How to accsess repo:
1. Add repository
```xml
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
```
2. Add the dependency
```xml
    <dependencies>
        <dependency>
            <groupId>com.github.Despical</groupId>
            <artifactId>ClassicDuels</artifactId>
            <version>1.0.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```

# Events 
```c#
Event name [since] [extra attributes]
```
- [CDGameJoinAttemptEvent](#cdgamejoinevent-cancellable) [1.0.0] [Cancellable]
- [CDGameLeaveAttemptEvent](#cdgameleaveattemptevent) [1.0.0]  
- [CDGameStartEvent](#cdgamestartevent) [1.0.0]
- [CDGameStopEvent](#cdgamestopevent) [1.0.0]
- CDRGameStateChangeEvent](#cdgamestatechangeevent) [1.0.0]
- [CDPlayerStatisticChangeEvent](#cdplayerstatisticchangeevent) [1.0.0]

## TRGameJoinEvent (Cancellable)
The event is called when a player is trying to join an arena.

#### Example:
```java
  @EventHandler
  public void onGameJoin(CDGameJoinAttemptEvent event) {
    event.getPlayer().sendMessage("You have joined " + event.getArena().getId());
    event.setCancelled(true);
    event.getPlayer().sendMessage("Or maybe not? :D");
  }
```
**event#getPlayer()** - returns player involved in this event

**event#getArena()** - returns arena player is playing (player is always in arena when this event is called)

## CDGameStartEvent
The event is called when the arena starts.

#### Example:
```java
  @EventHandler
  public void onGameStart(CDGameStartEvent event){
    for(Player p : event.getArena().getPlayers()){
      p.sendMessage("Game has started!");
    }
  }
```
**event#getArena()** - returns event arena

## CDGameLeaveAttemptEvent
The event is called when a player is trying to leave an arena.

#### Example:
```java
  @EventHandler
  public void onGameQuit(CDGameLeaveAttemptEvent event){
    event.getPlayer().sendMessage("You have quitted" + e.getArena().getId());
  }
```
**event#getPlayer()** - returns player involved in this event

**event#getArena()** - returns existing arena what player is attempting to leave

## CDGameStopEvent
The event is called when a game has ended.

#### Example:
```java
  @EventHandler
  public void onGameStop(CDGameStopEvent event){
    for(Player p : event.getArena().getPlayers()){
      p.sendMessage("Cool game? Maybe play again?");
    }
  }
```
**event#getArena()** - returns existing arena that is stopped

## CDGameStateChangeEvent
The event is called when a game arena state has changed.

#### Example:
```java
  @EventHandler
  public void onGameStateChange(CDGameStateChangeEvent event){
    ArenaState previous = event.getArena().getArenaState();
    ArenaState current = event.getArenaState();
    for(Player p : event.getArena().getPlayers()){
      p.sendMessage("Game state changed from " + previous.getFormattedName() + " to " + current.getFormattedName());
    }
  }
```

## CDPlayerStatisticChangeEvent
The event is called when the player receives a new statistic.

#### Example:
```java
    @EventHandler
    public void onStatChange(CDPlayerStatisticChangeEvent event){
        StatisticType stat = e.getStatisticType();
        int statNumber = e.getNumber();
        e.getPlayer().sendMessage("Your statistic " + stat.getName() + " has changed to " + statNumber);
    }
```
**event#getPlayer()** - returns player involved in this event

**event#getArena()** - returns arena player is playing (player is always in arena when this event is called)

**event#getStatisticType()** - returns statistic of StatsStorage.StatisticType enum

**event#getNumber()** - returns current value of statistic

# Stats Storage

## Table of contents
- [Retrieving online players stats](#retrieving-online-players-stats)
- [Requesting sorted statistics of all players](#requesting-sorted-statistics-of-all-players)
- [Statistic types](#available-statistic-types)

#### Retrieving online players stats
You can easily get online players stats using TNT Run API - Stats Storage class.

#### Example:
```java
    public int getWins(Player p){
        return StatsStorage.getUserStats(p, StatsStorage.StatisticType.WINS);
    }
```
Very easy, right?

#### Requesting sorted statistics of all players
To access sorted statistics HashMap with players you must call it from StatsStorage<br> class.

#### Example:
```java
    public void printBestStats(StatsStorage.StatisticType statistic){
        Map<UUID, Integer> statsMap = StatsStorage.getStats(statistic);
        UUID[] uuidsArray = (UUID[]) StatsStorage.getStats(statistic).keySet().toArray();
        
    for (int i = 0; i < 10; i++){
            Bukkit.broadcastMessage("#" + i + " UUID: " + uuidsArray[i] + ", stats: " + statsMap.get(uuidsArray[i]));
        }
    }
```
![Imgur](https://i.imgur.com/aR8BUxJ.png)

#### Available statistic types

| Statistic name (enum) | Statistic identifier<br>(string) (for<br>advanced things) | Persistent | Description |
| :-------------------: | :-------------------------------------------------------: | :--------: | :---------: |
| Kills | kills | true | Kills <br>amount |
| Deaths | deaths | true | Deaths <br>amount |
| WINS | wins | true | Wins <br>amount |
| LOSES | loses | true | Loses <br> amount |
| WIN_STREAK | winstreak | true | Current <br>streak |
| GAMES_PLAYED | gamesplayed | true | Total games<br>played |
| LOCAL_DAMAGE_DEALT | local_damage_dealt| false | How much<br>damage dealt |
| LOCAL_HEALTH_REGEN | local_health_regen | true | Total games<br>played |
| LOCAL_ACCURATE_HITS| local_accurate_hits| false | In-Game current<br>double jump amount |
| LOCAL_MISSED_HITS| local_missed_hits | false | In-Game current<br>double jump amount |
| LOCAL_SHOOTED_ARROWS| local_shooted_arrows | false | In-Game current<br>double jump amount |
| LOCAL_ACCURATE_ARROWS| local_accurate_arrows | false | In-Game current<br>double jump amount |
| LOCAL_WON| local_won | false | In-Game current<br>double jump amount |

## Manipulating player join/leave <br>attempts
### Join attempt
To force player to join specified arena you can use our **ArenaManager** class.
```java
  public void sendPlayerToArena(String arena, Player player){
    ArenaManager.joinAttempt(player, ArenaRegistry.getArena(arena));
  }

// or

  public void sendPlayerToArena(Arena arena, Player player){
    ArenaManager.joinAttempt(player, arena);
  }
```
![Imgur](https://i.imgur.com/BNzUUA0.png)
<br>After that you can check for **#isCancelled()** if join attempt was cancelled or <br>not.

### Leave attempt
You can also use **ArenaManager** class to force player to quit arena.
```java
  public void forcePlayerQuit(Player player){
    Arena arena = ArenaRegistry.getArena(player);
    ArenaManager.leaveAttempt(player, arena);
  }
```
![Imgur](https://i.imgur.com/BNzUUA0.png)