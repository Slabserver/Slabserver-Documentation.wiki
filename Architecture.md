## Introduction

<img align="right" width="100" src="https://github.com/Slabserver/Slabserver-Documentation/blob/main/dedicated/pterodactyl.png">

Our game servers are hosted on a dedicated Ubuntu server in Canada, rented through SoYouStart. In order to configure and manage our game servers and various community bots, we utilise [Pterodactyl](https://pterodactyl.io/).

## Game Servers

Pterodactyl runs all of our game servers and bots in isolated Docker containers. We can then manage these game servers and bots through the Pterodacyl UI panel, as well as the SFTP access it provides.
![Pterodactyl](https://github.com/Slabserver/Slabserver-Documentation/blob/main/game_servers/game_servers_ungrouped.png?raw=true "Pterodactyl")

We use two BungeeCord servers, referred to as our Proxy server, to connect several servers together. These Proxies makes maintaining our whitelist easy across all these servers, and Proxy 1 plays an instrumental role in the Resource World experience. This is explained further below.

While all these servers sit alongside each other, the diagram below represents the visual hierarchy that takes place.

![Game Servers](https://github.com/Slabserver/Slabserver-Documentation/blob/main/game_servers/game_servers_grouped.png?raw=true "Game Servers")

## Proxy Servers
Our proxy servers handle connections to all other game servers that sit 'below' them in the hierarchy.
![Proxy Servers](https://github.com/Slabserver/Slabserver-Documentation/blob/main/game_proxies/game_proxies.png?raw=true "Proxy Servers")

 Both Proxy servers utilise a shared set of MySQL databases for a number of use cases:

- __[Whitelist](https://github.com/Slabserver/Slabserver-Documentation/blob/main/whitelist.png) database__
  - Writes to this database to whitelist new players.
  - Reads from this database to authenticate connections.
- __[AdvancedBan](https://www.spigotmc.org/resources/advancedban.8695/) database__
  - Reads from this database to prevent banned members connecting.
- __[LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/) database__
  - Reads from this database to synchronise permissions across the Bungee network.
- __[PremiumVanish](https://www.spigotmc.org/resources/premiumvanish-stay-hidden-bungee-support.14404/) database__
  - Reads from this database to synchronise staff members vanished status across the Bungee network.

For all of our databases, [phpMyAdmin](https://www.phpmyadmin.net/) provides a useful web interface for access and administration.

## Main Network
<img align="right" width="550" src="https://github.com/Slabserver/Slabserver-Documentation/blob/main/networks/main_network.png"></img>


Our main network handles the survival and resource world, and collectively is considered to be our "Main" server.

In addition to the Proxy Databases, we use more MySQL databases in the main network for the following use cases:
<br><br>
- __[Resource World](https://docs.google.com/document/d/1mAUcbHMjBmDPOlGVmBZv9uOlfmKlUozNxNB5qkJeqpY/edit) Gatekeeper database__
  - Writes to this database to save entity data before transferring servers
  - Reads from this database to load entity data upon transferring servers
- __[CoreProtect](https://www.spigotmc.org/resources/coreprotect.8631/) database__
  - Writes to this database to log player progression and history
  - Reads to this database to restore previous server data
- __[Plan](https://www.spigotmc.org/resources/plan-player-analytics.32536/) database__
  - Writes to this database to log player analytics

As noted in the diagram, the Resource server does not interact with the Survival server directly, and vice versa. Players transferring from one server to another will go via the Proxy. The same is true of chatlogs too - note that messages are also not sent from the Resource Server to #ingamechat directly.
<br>

## Complete Network

While the above diagrams are broken down for easy visual reference and explanation, below is the complete network of all technical aspects of our community servers. Please note this is for completeness, rather than acting as aesthetic or extensive documentation, but should you have any questions feel welcome to ask us directly.
# 
Rendered with [Diagrams](https://diagrams.mingrammer.com) by mingrammer


