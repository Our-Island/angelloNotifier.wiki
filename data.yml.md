`data.yml` is the persistence file that stores the global notice history and each player's read state. Unlike `config.yml`, which is mainly intended for human editing, `data.yml` is mostly managed by the plugin itself. You can read it to inspect state or recover information, and careful manual edits are possible, but it should be treated as runtime data first and configuration second.

A fresh file starts out very small:

```yml
next-notification-id: 1
notifications: [ ]
players: { }
```

As soon as notices are created and players interact with them, the file expands into a structure with three main parts: the next notice ID counter, the stored notice list, and the per-player mailbox map.

A representative example looks like this:

```yml
next-notification-id: 4
notifications:
  - id: 1
    title: <gold>Welcome</gold>
    body:
      - Thank you for joining the network.
      - Please read the rules before playing.
    created-by: CONSOLE
    created-at: 1713552000000
    lifetime: 2
  - id: 3
    title: <red>Maintenance</red>
    body:
      - The network will restart in 10 minutes.
    created-by: Alice
    created-at: 1713552600000
    lifetime: 1
players:
  11111111-2222-3333-4444-555555555555:
    last-known-name: ExamplePlayer
    states:
      "1":
        preview-count: 1
        read: false
        first-seen-at: 1713552100000
        read-at: 0
      "3":
        preview-count: 1
        read: true
        first-seen-at: 1713552610000
        read-at: 1713552625000
```

## `next-notification-id`

`next-notification-id` is the global counter used when a new notice is created. If the current value is `4`, the next new notice will be written as notice `#4`, and the counter will then advance again.

This value is not reduced when a notice is deleted. That is intentional. angelloNotifier keeps notice IDs stable, so deleting notice `#2` does not cause notice `#3` to become `#2`. Stable IDs make command references and historical discussion much less confusing.

## `notifications`

`notifications` is the global notice history. Each entry represents one published notice and stores the exact content needed to print it again later.

`id` is the stable numeric notice ID. `title` is the MiniMessage-supported title line. `body` is a YAML list of body lines, which is why multi-line notices can be preserved cleanly. `created-by` stores the username that created the notice or `CONSOLE` if it came from the console. `created-at` is the Unix timestamp in milliseconds. `lifetime` stores the effective lifetime for that specific notice.

Because lifetime is persisted with the notice, the meaning of that notice does not change later if the administrator changes the default lifetime in `config.yml`. Existing notices keep the lifetime they were created with.

## `players`

`players` is a map keyed by player UUID. Each UUID points to one stored mailbox entry. Remember that this mailbox is not a private copy of the global history. It is the player's state record for the shared notice list.

Each player entry stores `last-known-name`, which is simply the most recent username the plugin saw for that UUID, and `states`, which contains notice-specific read information for that player.

## `players.<uuid>.states`

`states` is keyed by notice ID written as a string in YAML. Each value holds the per-player state for one notice.

`preview-count` records how many automatic previews the player has received for that notice. This is what lifetime is compared against. `read` records whether the notice is currently considered read for that player. `first-seen-at` stores the first time the plugin ever previewed or explicitly marked the notice for that player. `read-at` stores the moment the notice became read for that player. If the notice has never been marked read, that field remains `0`.

A notice can become read in two normal ways. The first is automatic: if repeated join previews cause `preview-count` to reach the notice lifetime, the plugin marks the notice as read. The second is manual: when the player uses `/angello show <id>`, the plugin immediately marks the notice as read because the player deliberately opened it.

## Deletion behaviour

When an administrator deletes a notice, the notice entry is removed from `notifications`, but the global ID sequence still does not change. The plugin also removes stored state entries for that notice from every player's mailbox. That cleanup prevents stale read-state data from building up for notices that no longer exist.

## Manual editing advice

If you need to inspect or repair `data.yml`, stop the proxy first or make sure you understand that the plugin may overwrite the file again on its next save cycle. The safest workflow is to stop the proxy, back up the file, make the change, and then start the proxy again.

Be careful with notice IDs, UUID keys, and indentation. A malformed UUID entry will be skipped on load, and a malformed notice entry may be ignored. If you only need to remove a notice, the preferred method is still `/angello delete <id>` rather than editing the YAML by hand.
