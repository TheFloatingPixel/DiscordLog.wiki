DiscordLog allows you to customize what events will be logged, and the log messages themselves. This page shows how to change them!

## Customizing logged events

To customize logged events, you should add or remove items from the logged-events list. Commenting out the lines that you don't want will also work. You can find the list of all available events [here](https://github.com/TheFloatingPixel/DiscordLog/wiki/Configuration-File#logged-events).

### Examples

```yaml
logged-events:
  - player-join
  - player-disconnect
```
This configuration will only log players connecting and disconnecting from the server

```yaml
logged-events:
#   Commenting out the stuff that you don't want also works
#  - player-command-execution
#  - console-command-execution
#  - player-join
#  - player-disconnect
#  - player-kick
  - player-death
#  - player-respawn
  - player-kill-entity
  - player-kill-named-entity
```
This configuration will only log players killing entities and dying themselves

```yaml
logged-events:
  - player-command-execution
  - console-command-execution
  - player-join
  - player-disconnect
  - player-kick
  - player-death
  - player-respawn
  - player-kill-entity
  - player-kill-named-entity
```
This configuration will log everything

## Customizing log messages

Log messages can also be customized. They can have embedded arguments, and use discord-specific formatting.

To change a log message, change the text of it in the `messages` section.

**Example**
```yaml
messages:
  player-command: "Someone just sent a command." # The default is "Player **#{player}** executed the command ``#{command}``"
```

### Discord Formatting
| Format        | Syntax                | Result
|---------------|-----------------------|-----------------|
| Bold          | `**Bold text**`       | ![obraz](https://user-images.githubusercontent.com/110129491/192137699-7925b576-9d3e-42f9-b47d-3b8d4713736b.png)   |
| Italic        | `_Italic text_`       | ![obraz](https://user-images.githubusercontent.com/110129491/192137703-1225471c-9c08-4673-9d12-738b96eca807.png)   |
| Underline     | `__Underlined text__` | ![obraz](https://user-images.githubusercontent.com/110129491/192137607-f37bddf3-88cb-423a-ae98-f723ce68c677.png) |
| Strikethrough | `~~Strikethrough~~`   | ![obraz](https://user-images.githubusercontent.com/110129491/192137716-7f8db881-4a2a-46d4-b378-485990001688.png) |
| Spoiler       | `\|\|Spoiler\|\|`     | ![obraz](https://user-images.githubusercontent.com/110129491/192137671-4fd13862-e17c-43bb-a012-5583755bc15b.png) |
| Blockquote    | `> Quote`             | ![obraz](https://user-images.githubusercontent.com/110129491/192137747-dd374239-4069-4050-9842-a9f1baab94d6.png) |
| Inline code   | `` `/say hello` ``      | ![obraz](https://user-images.githubusercontent.com/110129491/192138253-e7462cb5-11fa-482d-92cb-b928fce541f4.png) |

**Example**
```yaml
messages:
  player-command: "**Someone just sent a command in bold.**"
```

### Embedding arguments

Embedded arguments are a way to insert context-specific text into a message. The syntax for embedding an argument is `#{<argument name>}`.

For example a message defined in the config as this
```yaml
messages:
  player-command: "Player **#{player}** executed the command ``#{command}``"
```
could result in one of the following messages (depending on the command executed and player sending the command)
![obraz](https://user-images.githubusercontent.com/110129491/192138732-e43ffae8-5eb2-4b49-97f1-db7ee3dea5ed.png)
![obraz](https://user-images.githubusercontent.com/110129491/192138761-5125f7dd-0b5d-4f61-a47e-d56e5b10b5ae.png)

> **Warning**
> 
> The backtick (`` ` ``) is an escape character in parameters (eg. `` `#{param} `` will render as ``#{param}``, whereas ``#{param}`` would show the value of param). If you want to use the discord inline code formatting syntax, you have to use a double backtick (``` `` ```). The syntax for a parameter wrapped in inline code would be ``` ``#{param}`` ```

### Emojis

Log messages can also use Discord emojis, for example:
```yaml
messages:
  player-command: ":desktop: Player **#{player}** executed the command ``#{command}``"
```

If you want to use a server-specific emoji, do this:
1. Select the emoji from the emoji panel
2. Add a backslash (`\`) before the emoji
3. Send the message (it should look something like this: `<:barrier:12345678901234567>`)
4. Copy the resulting message and paste it into your config

The resulting config would be:
```yaml
messages:
  player-command: "<:barrier:12345678901234567> Player **#{player}** executed the command ``#{command}``"
```