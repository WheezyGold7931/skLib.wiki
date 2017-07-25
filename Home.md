# Welcome to the skLib wiki!

***

## Random Syntax Table:
| Name | Type | Awful Syntax | Example |
| ------ | ------ | -------------------- | -------- |
| VPN/Proxy Check | Condition | `%string% is [a] (proxy\|vpn)` | if "8.8.8.8" is a proxy: |
| Clicked Item | Expression | `[sk[-]Lib][ ]clicked item` | set {_item} to clicked item |
| Clicked Row | Expression | `[sk[-]Lib][ ]clicked row` | set {_row} to clicked row |
| Clicked Slot | Expression | `[sk[-]Lib][ ]clicked slot` | set {_slot} to clicked slot|
| Description of Command | Expression | `[the] description (holding\|of) [command] %string%` | set {_d} to decription of command "/sklib" |
| Permission of Command | Expression | `[the] permission (holding\|of) [command] %string%` | set {_p} to permission of command "/sklib" |
| Plugin of Command | Expression | `[the] plugin (holding\|of) [command] %string%` | set {_p} to plugin of command "/sklib" |
| Formatted Date of Player | Expression | `[the] formatted date (of\|for) [player] %player%` | set {_d} to the formatted date for player |
| SHA-256 Hash of String | Expression | `[the] sha[-]256 hash of [string] %string%` | set {_md5} to the sha256 hash of "A string" |
| New Public Pastebin Paste | Expression | `[a] [new] public paste[ ][bin] [with] title[d] %string% [with] (text\|body\|contents) %string%` | set {_url} to a new public paste with title "Pasted with skLib" with text "This is the paste" |
| New Un-Listed Pastebin Paste | Expression | `[a] [new] un[-\| ]listed paste[ ][bin] [with] title[d] %string% [with] (text\|body\|contents) %string%` | set {_url} to a new unlisted paste with title "Pasted with skLib" with text "This is the paste" |
| Player's Timezone | Expression | `[the] timezone of [the player] %player%` | set {_tz} to the timezone of player |

## World Syntax Table:
| Name | Type | Awful Syntax | Example |
| ------ | ------ | -------------------- | -------- |
| Relight Chunk | Effect | `relight [chunk] %chunk%` | on chunk load: relight chunk event-chunk |

## 2FA Syntax Table:
| Name | Type | Awful Syntax | Example |
| ------ | ------ | -------------------- | -------- |
| URL of 2FA QR Code | Expression | `[the] QR( \|-)Code [url] (for\|of) the (two\|2)[( \|-)]factor [secret] code %string% with [account] name %string%` | set {_qr} to the QR-Code of the two-factor secret code {_clientSecret} with account name "skLib_2FA" |
| Current 2FA of Secret | Expression | `the [current] (two\|2)[( \|-)]factor code of [secret code] %string%` | set {_c} to the current two-factor code of secret code {_clientSecret} |
| New 2FA Secret | Expression | `[a] new (two\|2)[( \|-)]factor [base[( \|-)]32] secret code` | set {_clientSecret} to a new two-factor base-32 secret code |

## Redis Syntax Table:
| Name | Type | Awful Syntax | Example |
| ------ | ------ | -------------------- | -------- |
| Redis Message Received | Event | `[on][ ]redis msg` | redis msg: |
| Send Redis Message | Effect | `send redis message %string% over channel %string%` | send redis message "Hey What's Up?" over channel "channel1" |
| Do Local Redis Event | Effect | `do local redis event with message %string% over channel %string%` | do local redis event with message "Wow, this will not go on redis but will trigger the event on the local server" over channel "channel1"
| Set Redis Variable | Effect | `set redis variable %string% to %string%` | set redis variable "variable" to "value" |
| Delete Redis Variable | Effect | `delete redis variable %string%` | delete redis variable "variable" |
| Flush All Redis Variables | Effect | `flush all redis variables` | flush all redis variables |
| Redis Connected | Expression | `redis connected` | set {_bool} to redis connected |
| Redis IP | Expression | `redis ip` | set {_ip} to redis ip |
| Redis Port | Expression | `redis ip` | set {_port} to redis port |
| Redis Channels | Expression | `redis channels` | set {_list} to redis channels |
| Redis Variable | Expression | `redis variable %text%` | set {_value} to redis variable "variable" |
| Redis Channel | Event Value(redis msg) | `redis channel` | set {_channel} to redis channel |
| Redis Message | Event Value(redis msg) | `redis message` | set {_message} to redis message |