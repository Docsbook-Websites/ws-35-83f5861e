```markdown
---
title: Comprehensive Reference for Pixel Forge Parameters
description: Discover essential parameters and commands for Pixel Forge to enhance your indie game development experience.
---

# Pixel Forge Parameters Reference

This reference page provides a detailed overview of the parameters and commands available in Pixel Forge, organized by category. Use this guide to optimize your game development process.

## Graphics Settings

| Parameter/Command       | Type          | Description                                         | Example                    |
|-------------------------|---------------|-----------------------------------------------------|----------------------------|
| `resolution`            | String        | Sets the game resolution.                           | `1920x1080`                |
| `antiAliasing`         | Boolean       | Enables or disables anti-aliasing for smoother edges. | `true`                     |
| `textureQuality`        | Enum          | Adjusts the quality of textures. Options: Low, Medium, High. | `High`                     |
| `shadowQuality`         | Enum          | Specifies the detail level of shadows. Options: Low, Medium, High. | `Medium`                   |

## Audio Settings

| Parameter/Command       | Type          | Description                                         | Example                    |
|-------------------------|---------------|-----------------------------------------------------|----------------------------|
| `bgmVolume`             | Float         | Sets the background music volume level.            | `0.75`                     |
| `sfxVolume`             | Float         | Adjusts the sound effects volume level.            | `0.85`                     |
| `mute`                  | Boolean       | Mutes all audio output.                            | `false`                    |

## Physics Settings

| Parameter/Command       | Type          | Description                                         | Example                    |
|-------------------------|---------------|-----------------------------------------------------|----------------------------|
| `gravity`               | Vector3       | Defines the gravity vector affecting all objects.  | `0, -9.81, 0`              |
| `collisionDetection`     | Enum          | Sets the type of collision detection. Options: Continuous, Discrete. | `Continuous`               |
| `friction`              | Float         | Adjusts the friction coefficient for surfaces.     | `0.5`                      |

## Networking Settings

| Parameter/Command       | Type          | Description                                         | Example                    |
|-------------------------|---------------|-----------------------------------------------------|----------------------------|
| `maxPlayers`            | Integer       | Defines the maximum number of players in a session. | `16`                       |
| `serverPort`           | Integer       | Sets the port for the game server.                 | `7777`                     |
| `enableNATTraversal`    | Boolean       | Enables NAT traversal for better connectivity.     | `true`                     |

## Gameplay Settings

| Parameter/Command       | Type          | Description                                         | Example                    |
|-------------------------|---------------|-----------------------------------------------------|----------------------------|
| `difficulty`            | Enum          | Sets the game difficulty level. Options: Easy, Medium, Hard. | `Medium`                   |
| `gameMode`             | Enum          | Specifies the game mode. Options: Singleplayer, Multiplayer. | `Multiplayer`              |
| `spawnRate`            | Float         | Adjusts the rate at which new entities spawn.     | `1.5`                      |

Use this reference to configure your game settings effectively in Pixel Forge. Tailor your parameters to create the immersive experiences your players will love.
```