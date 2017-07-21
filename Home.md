# Welcome to the skLib wiki!

***

## Syntax Table:
| Name | Type | Awful Syntax | Example |
| ------ | ------ | -------------------- | -------- |
| Always false | Condition | `false is true` or `true is false` |  if true is false |
| Always true | Condition | `true is true` or `false is false` | if true is true |
| VPN/Proxy Check | Condition | `%string% is [a] (proxy\|vpn)` | if "8.8.8.8" is a proxy: |
| Clicked Item | Expression | `[sk[-]Lib][ ]clicked item` | set {_item} to clicked item |
| Clicked Row | Expression | `[sk[-]Lib][ ]clicked row` | set {_row} to clicked row |
| Clicked Slot | Expression | `[sk[-]Lib][ ]clicked slot` | set {_slot} to clicked slot|
| Description of Command | Expression | `[the] description (holding\|of) [command] %string%` | set {_d} to decription of command "/sklib" |
| Permission of Command | Expression | `[the] permission (holding\|of) [command] %string%` | set {_p} to permission of command "/sklib" |
| Plugin of Command | Expression | `[the] plugin (holding\|of) [command] %string%` | set {_p} to plugin of command "/sklib" |
| URL of 2FA QR Code | Expression | `[the] QR( \|-)Code [url] (for\|of) the (two\|2)[( \|-)]factor [secret] code %string% with [account] name %string%` | set {_qr} to the QR-Code of the two-factor secret code {_clientSecret} with account name "skLib_2FA" |
| Current 2FA of Secret | Expression | `the [current] (two\|2)[( \|-)]factor code of [secret code] %string%` | set {_c} to the current two-factor code of secret code {_clientSecret} |
| New 2FA Secret | Expression | `[a] new (two\|2)[( \|-)]factor [base[( \|-)]32] secret code` | set {_clientSecret} to a new two-factor base-32 secret code |