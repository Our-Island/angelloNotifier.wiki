`config.yml` is the main behaviour file for angelloNotifier. The plugin writes it on first startup and reads it again during reload. In normal use, this is the file you adjust when you want to change how many notices appear on one page, how join previews behave, which servers should be ignored for join processing, what language pack should be used, or whether a sound should be played when a notice is shown automatically.

The default file currently looks like this:

```yml
# ============================================================
# angelloNotifier Configuration
# ============================================================
lang: "zh_cn"

settings:
  inbox-page-size: 10
  join-preview-batch-size: 1
  default-notification-lifetime: 2
  ignored-servers:
    - auth
    - limbo

sound:
  enabled: true
  name: "minecraft:block.note_block.pling"
  volume: 1.0
  pitch: 1.2
```

## `lang`

The `lang` field selects the language bundle from `src/main/resources/lang/` or from the copied files in the plugin folder if you ship custom ones. In the current project, `en_us` and `zh_cn` are provided. The value is read as a plain language key, so `lang: "en_us"` switches the plugin to English, while `lang: "zh_cn"` switches it to Simplified Chinese.

This setting affects command feedback, inbox output, help text, status messages, and other user-facing strings. It does not change the content of notices themselves. If an administrator sends a notice in English, the notice remains English even if the plugin language is Chinese, because notice text is stored as content rather than translated keys.

## `settings.inbox-page-size`

`inbox-page-size` controls how many notices are shown on one page when a player uses `/angello inbox` or an administrator uses `/angello list`. The plugin reads the full notice history, orders it by descending notice ID, and then slices that history into pages using this number.

A small value keeps the chat output short and easy to scan. A larger value shows more history at once but also makes each page denser. There is no universal best choice; ten is a sensible default for most networks because it keeps each page readable while still reducing the need to flip pages constantly.

## `settings.join-preview-batch-size`

`join-preview-batch-size` controls how many unread notices are automatically previewed when a player reaches an eligible server during a session. If the value is `1`, the player sees one unread notice at join time and the rest remain available in the inbox. If the value is `3`, the plugin will preview up to three unread notices in descending ID order before stopping.

This setting is important if your network produces notices frequently. A small number avoids flooding a returning player with too much text at once. A larger number can make sense if notices are rare and you want players to catch up more aggressively as soon as they join.

## `settings.default-notification-lifetime`

`default-notification-lifetime` is the fallback lifetime for a notice when the administrator does not specify one in `/angello send`. Lifetime is not an expiration timer in minutes or hours. Instead, it is the number of automatic previews a player may receive before the notice is marked as read for that player.

If the default lifetime is `2`, a newly created notice may be shown automatically twice to a player before the plugin stops treating it as unread for join previews. A manual open with `/angello show <id>` still marks it read immediately, because the player explicitly chose to view it.

When a notice is sent with an explicit lifetime, that notice-level value overrides the default. In other words, the config value defines the normal policy, and the command can override it for special cases.

## `settings.ignored-servers`

`ignored-servers` is the list of backend server names that should not count as a real join target for automatic previews. The names are matched against the current backend server name seen by Velocity. This is especially useful for auth servers, limbo servers, queue servers, and transfer hubs that exist only as entry or holding points.

Suppose a player first joins the proxy and lands on `auth`. If `auth` is listed here, angelloNotifier will not consume join previews yet. Later, when the player moves from `auth` to a normal gameplay server, the plugin treats that moment as the effective join and processes unread previews there instead.

This behaviour matters because lifetime is tied to automatic previews. Without ignored servers, a notice could be counted as previewed in a place where the player is not ready to read it.

## `sound.enabled`

`sound.enabled` turns the automatic preview sound on or off. When enabled, players who receive an automatic preview hear the configured Adventure sound together with the notice output. When disabled, notices are still shown normally; only the sound effect is removed.

If your network prefers a quieter join experience, turning this off is the simplest approach. If your network relies on the sound as an attention signal, leave it enabled and tune the sound parameters below.

## `sound.name`

`sound.name` is the namespaced sound key used when playing the preview sound. The current default is `minecraft:block.note_block.pling`. The key should be a valid Adventure sound identifier that clients recognize.

Because the plugin runs on the proxy, this setting is best kept to simple, widely supported Minecraft sounds. A valid key gives players a lightweight audible hint that a notice has just been shown.

## `sound.volume`

`sound.volume` controls how loud the preview sound is. The value is passed directly into the Adventure sound call. `1.0` is the ordinary full-volume default and is usually a safe starting point.

## `sound.pitch`

`sound.pitch` controls the pitch of the preview sound. The default `1.2` creates a slightly brighter pling than the vanilla base pitch. Lower values sound deeper; higher values sound sharper.

## Reload behaviour

After editing `config.yml`, you can restart the proxy or use `/angello reload`. Reload re-reads the configuration and language bundle, so text and behaviour changes take effect without requiring a full proxy restart in normal cases.

If you make a mistake in YAML formatting, fix the file before reloading again. As with any YAML-based plugin, consistent indentation and valid quoting matter.
