## Introduction

<img align="right" width="100" src="https://github.com/Slabserver/Slabserver-Documentation/blob/main/dedicated/pterodactyl.png">
Our game servers are hosted on a dedicated Ubuntu server in Canada, rented through SoYouStart. In order to configure and manage our game servers, we utilise Pterodactyl.

## Game Servers

Pterodactyl runs all of our game servers in isolated Docker containers. We can then manage these game servers through the Pterodacyl UI panel, as well as the SFTP access it provides.
![Pterodactyl](https://github.com/Slabserver/Slabserver-Documentation/blob/main/game_servers/game_servers_ungrouped.png?raw=true "Pterodactyl")

We use two BungeeCord servers, referred to as our Proxy server, to connect several of these servers together. This is used to make maintaining the whitelist easy across all these servers, and for our Survival server plays an instrumental role in the Resource World experience. This is explained further below.

While all these servers sit alongside each other, the diagram below represents the visual hierarchy that takes place.

![Game Servers](https://github.com/Slabserver/Slabserver-Documentation/blob/main/game_servers/game_servers_grouped.png?raw=true "Game Servers")

## Main Network
<img align="right" width="500" src="https://github.com/Slabserver/Slabserver-Documentation/blob/main/networks/main_network.png">


Our main network handles the survival and resource world, and collectively is considered to be our "Main" server.
We use MySQL databases for a number of use-cases:
- Synchronising entity data between Survival and Resource servers
- Synchronising staff members [PremiumVanish](https://www.spigotmc.org/resources/premiumvanish-stay-hidden-bungee-support.14404/) status between Survival and Resource servers
- Storing [CoreProtect](https://www.spigotmc.org/resources/coreprotect.8631/) data
- Storing [Plan](https://www.spigotmc.org/resources/plan-player-analytics.32536/) player analytics

For these databases, [PHPMyAdmin](https://www.phpmyadmin.net/) provides a web interface for access and administration.

## Second Network

![Second Network](https://github.com/Slabserver/Slabserver-Documentation/blob/main/networks/second_network.png?raw=true "Second Network")

Whitelist database?

## Complete Network

While the above diagrams are broken down for easy visual reference and explanation, below is the complete network of all technical aspects of our community servers. Please note this is for exhibition, rather than acting as extensive documentation, but should you have any questions feel welcome to ask us directly.

 ---
Rendered with [Diagrams](https://diagrams.mingrammer.com/0) by mingrammer


