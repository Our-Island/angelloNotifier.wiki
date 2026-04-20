This page describes the command surface of angelloNotifier as it exists in the current project. The base command is `/angello`, and the plugin also registers `/angellonotifier`, `/anno`, and `/noticeboard` as aliases.

In normal use, players only need a very small subset of the command tree. Administrators get the publishing and maintenance commands. The plugin is designed so that ordinary players can still access the root command and its player-facing subcommands, while permission checks are applied only where administrative actions begin.

## Permissions

`angello.use` is the general player-facing permission node. `angello.admin` grants administrative actions such as sending, importing, listing, deleting, and reloading notices.

Depending on your permission setup, you may choose to grant `angello.use` to all players by default and reserve `angello.admin` for staff. That is the expected arrangement for most networks.

## Player commands

### `/angello`

Running the base command without arguments prints the plugin help output. This is the quickest way for a player to see the available inbox and viewing commands.

### `/angello inbox [page]`

This command prints one page of the notice board history to chat. If no page is supplied, the plugin starts at page `1`. Notices are shown in descending ID order, so the newest notices appear first.

The inbox is a history view, not an unread-only view. A player can therefore use it to reopen older notices long after they have already been marked read. Each line indicates whether the notice is currently read or unread for that specific player, and clicking an entry reprints that notice through the show command behaviour.

### `/angello show <id>`

This command prints the full content of one notice. If the source is a player, the plugin also marks that notice as read for that player. This is intentional: opening a notice manually is treated as an explicit acknowledgement.

If the requested ID does not exist, the plugin reports that the notice was not found.

### `/angello unread`

This command reports how many notices are still unread for the executing player. It is a quick status check, especially useful if automatic join previews are configured to show only a small number of notices at a time.

## Administrator commands

### `/angello send <title> || <body> [|| lifetime]`

This is the main publishing command. The command parser splits the payload into segments around `||`.

The first segment is the notice title. The second segment is the notice body. The optional third segment is the notice lifetime for that one notice only. If the third segment is omitted, the plugin uses `settings.default-notification-lifetime` from `config.yml`.

Examples:

```text
/angello send <gold>Maintenance</gold> || <red>The network will restart in 10 minutes.</red>
```

```text
/angello send <yellow>Reminder</yellow> || Please read the event rules before joining. || 3
```

If the body should contain multiple lines, you can use actual line breaks or `\n` inside the body segment. Empty body lines are ignored when the notice is created.

When a notice is successfully created, the plugin assigns it the next stable ID, stores it in `data.yml`, and immediately previews it to online players who are currently on non-ignored servers.

### `/angello import <uri>`

This command reads a notice definition from a URI, converts it into a notice, and publishes it through the same normal creation flow used by `/angello send`. It is intended for cases where the notice content is long enough that entering it directly in chat is inconvenient, or where another tool is generating notice files ahead of time.

The plugin also accepts the following subcommand aliases:

* `/angello uri <uri>`
* `/angello import-uri <uri>`
* `/angello send-uri <uri>`

The URI may point to a local file or a remote resource, depending on what the runtime environment allows. In practical terms, this means paths such as `file:///...` and normal `http(s)://...` URLs can be used, and a plain local path may also be accepted as a file source.

The imported file must be a JSON object in the following format:

```json
{
  "title": "Title",
  "body": [
    "ABC",
    "ABC"
  ],
  "lifetime": 2,
  "created_by": "USER",
  "created_at": "2026-04-20 08:23:48"
}
```

Only `title` and `body` are required.

`body` may be either a single string or an array of strings. A single string is treated as the full body, while an array becomes multiple body lines in the stored notice.

`lifetime` is optional. If it is omitted, the plugin falls back to `settings.default-notification-lifetime` from `config.yml`.

`created_by` is also optional. If it is omitted, the plugin uses the command executor as the creator. When the command is run from console, the stored creator becomes `CONSOLE`.

`created_at` is optional as well. It may be provided either as a formatted date-time string or as a timestamp. If it is omitted, the plugin uses the current time at import. If a string or timestamp cannot be parsed correctly, the import fails instead of silently writing incorrect notice metadata.

A successful import behaves like a normal notice send: the plugin assigns the next stable global ID, stores the notice in `data.yml`, and previews it to eligible online players.

### `/angello list [page]`

This command shows the administrator view of the stored notice list. Like the player inbox, it is paged and sorted by descending notice ID. Unlike the player inbox, it is intended for management and therefore includes administrative context such as who created the notice and what lifetime is currently attached to it.

This command is especially useful when deciding which notice ID to reopen, verify, or delete.

### `/angello delete <id>`

This command deletes a notice by its ID. The plugin also accepts `/angello del <id>` and `/angello remove <id>`, and the same works through aliases such as `/anno delete <id>`.

Deletion removes the notice from the global history and also removes that notice's state entries from every stored player mailbox. What it does not do is renumber the remaining notices. If you delete notice `#7`, that number remains absent from the history rather than being recycled.

### `/angello reload`

This command reloads `config.yml` and the active language bundle. It is the correct command to use after changing plugin settings or editing the language files.

Reload does not rebuild historical notice content, because notice content is stored directly in `data.yml`. In other words, it updates behaviour and translated messages, not the already-saved text of existing notices.

## Notes on output and behaviour

angelloNotifier prints single-line results with the notice board prefix on the same line. For multi-line notice blocks, the prefix is printed as the first line and the notice content follows beneath it. This keeps short feedback compact while preserving a clean block layout for full notice output.

Notice titles and bodies support MiniMessage. If you are writing staff tools or documenting usage for other administrators, remember that malformed MiniMessage in a notice is still malformed content. The plugin will store what it receives, so it is worth checking styled notices before using them in production.

The import command does not introduce a separate notice type. Imported notices and manually sent notices are stored in the same history, use the same global IDs, participate in the same unread and lifetime logic, and can be reopened or deleted in exactly the same way.