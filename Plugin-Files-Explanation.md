# Table of contents

#### Basic files

- [arenas.yml](#arenasyml)
- [bungee.yml](#bungeeyml)
- [config.yml](#configyml)
- [mysql.yml](#mysqlyml)

#### Additional content

- [Stats storage types](#stats-storage-types)

## Basic files 

### arenas.yml

This file is only for in-game usage. It's not recommended to edit it while the
server is on! The file contains all information about created arenas.

### bungee.yml

BungeeCord configuration is there. You must enable bungee support first in<br> **config.yml**. Set **BungeeActivated** to true to enable it.<br>
![Imgur](https://i.imgur.com/eKe71oa.png)

### config.yml

config.yml is very well commented. No need to explain more any part of it.

##### Part of config.yml

![Imgur](https://i.imgur.com/Tmt3k3p.png)

#### mysql.yml
Here you can set up MySQL plugin configuration. You need to enable MySQL<br> first in **config.yml**. Set **DatabaseActivated** option to **true**.

**This is mysql.yml file with explanations of individual options.**<br>
![Imgur](https://i.imgur.com/AvBrlqA.png)

## Additional content

### Stats storage types

### Current stats storage types for player statistics:
- Flat file (.yml) - enabled by default
- MySQL (database) - can be enabled in config.yml (see [mysql.yml](#mysqlyml))



