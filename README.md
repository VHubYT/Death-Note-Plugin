**Cause of death**

In the notebook, write the player's name, a colon and the cause, all on one line:

```
Steve: slipped on a wet stair
```

After the normal delay (40 seconds by default), Steve dies and everyone sees `Steve died: slipped on a wet stair`. If you only write `Steve`, the message is `Steve died of a heart attack.`

- The cause only changes the death message. The plugin doesn't act it out, so "fell off a cliff" won't make anyone fall.
- It can be up to 80 characters. If it's longer, the entry is refused and only the writer is told.
- It's always shown as plain text, so colors and clickable links don't work.
- You can't add a cause to a name you've already written while that death is still pending.

The delay, length limit, default cause and message wording can all be changed in `config.yml`.

**Permission for `/dn`**

`/dn` is short for `/deathnote`, and the permission depends on what you type after it:

| Command | Permission | Who has it by default |
| --- | --- | --- |
| `/dn` or `/dn random` | `deathnote.command.random` | operators |
| `/dn rules` | `deathnote.command.rules` | everyone |
| `/dn reload` | `deathnote.command.reload` | operators |

To let someone who isn't an operator hand out the notebook, give them `deathnote.command.random`. With LuckPerms, for example, that's `/lp user <name> permission set deathnote.command.random true`.
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
**Note that this plugin made by AI**
Original Plugin: https://modrinth.com/plugin/death-note-voidkni
