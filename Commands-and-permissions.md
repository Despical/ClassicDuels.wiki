## Table of contents

- [Player Commands](#-player-commands)
- [Admin Commands & Permissions](#-admin-commands)
- [Basic Permissions](#basic-permissions)

### Commands and permissions

```c#
[required argument] (optional argument)
```

#### 🔵 Player commands

| Command                 | Permissions | Description |
| :------:                | :---------: | :---------  |
| /cd arenas | cd.arenas | Opens a gui that filled with<br> current arenas to join |
| /cd join<br>[arena] | cd.join.%arena%<br>cd.join.* (all arenas) | Joins specified arena |
| /cd<br>randomjoin| Requires permission<br>**cd.join.*** to access<br>all arenas| Joins random arena|
| /cd stats<br>(player) | None | Shows your stats |
| /cd layout| None | Opens the layout editor.|
| /cd leave | None | Quits current game. You can<br>disable game quit in config.yml |
| /cd top<br>[statistic] | None | Shows TOP 10 players<br>of specified statistic |

#### 🔴 Admin commands

| Command | Permissions | Description | Valid<br>executors |
| :-----: | :---------: | :---------: | :----------------: |
| None | cd.updatenotify | Notifies about<br> plugin update<br> on the join | Player |
| None | **cd.admin.sign.create**<br>(creating signs by hand)<br>**cd.admin.sign.break**<br>(destroying signs) | You can create or<br>break signs with<br>those permissions | Player |
| /cd create [ID] | cd.admin.create | Creates new<br> arena with<br> specified name | Player |
| /cd edit [arena] | cd.admin.edit | Opens setup<br>editor for the<br>existing arena | Player |
| /cd help | cd.admin | Shows admin<br>commands | Player/Console |
| /cd list | cd.admin.list | Prints list of<br> available arenas | Player/Console |
| /cd reload | cd.admin | Reloads all game<br> instances they<br> will be stopped.<br>Usage highly discouraged! | Player/Console |
| /cd delete [arena] | cd.admin.delete | Deletes specified<br> arena | Player/Console |
 
### Basic Permissions
Basic premissions are default permissions for games. Default permissions can be found<br> in **config.yml**
```yaml
Basic-Permissions:
  # <arena> represents arena name (NOT MAP NAME), for example: 'cd.join.CD02'
  # use 'cd.join.*' to enable access to all arenas
  Join-Permission: "cd.join.<arena>"
```