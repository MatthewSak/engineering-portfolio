# AMP status to Discord

[Project index](README.md) · [Source repository](https://github.com/MatthewSak/AMP-Discord-Webhook)

A small JavaScript utility for checking an AMP application instance and surfacing its state in Discord. I built it to make routine server-state checks visible in a channel I already used.

| | Details |
| --- | --- |
| **Runtime** | Node.js |
| **Input** | State reported by a configured AMP instance |
| **Output** | Discord webhook update |
| **Evidence** | Published script, package manifest and setup notes |

## How it works

The script signs in to the configured AMP panel, reads the selected application instance and sends its status to a Discord webhook. The documented states are running, stopped, starting, stopping, updating and sleeping. The application-state model gives the channel more context than a single online/offline flag.

## Source and configuration

The original repository has [`DiscordWebhook.js`](https://github.com/MatthewSak/AMP-Discord-Webhook/blob/main/DiscordWebhook.js) and its [dependency manifest](https://github.com/MatthewSak/AMP-Discord-Webhook/blob/main/package.json). The [upstream README](https://github.com/MatthewSak/AMP-Discord-Webhook#readme) lists the settings and launch command. Use your own authorized instance and keep the panel login and webhook URL in a private local configuration.
