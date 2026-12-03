# ValkyriaRename

Two-stage item renaming tags for Mira.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraRename_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Valkyria-Rename/releases/download/dev-1.18.2/MiraRename_1.18.2.jar) |
| **Paper 1.21.11–26.3** | Java 21 baseline; Paper 26.3 requires Java 25 | `ValkyriaRename_1.21.11-26.3.jar` | [Download modern JAR](https://github.com/FiveSOCE/Valkyria-Rename/releases/download/valkyria-modern-1.21.11-26.3/ValkyriaRename_1.21.11-26.3.jar) |

**Build status:** Modern build passed ([CI run 46897740079](https://github.com/FiveSOCE/Valkyria-Rename/actions/runs/46897740079)), source `2dc41f20fe44de41fc77a5bf1b470ad20216633f`. Published JAR SHA-256: `36c08cf7c7eda318dcfcdb40f729e1c81a74b25f58d1806fe77b950251fb9b44`. In-game testing remains outstanding.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Valkyria-Rename/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Valkyria-Rename) · [All releases](https://github.com/FiveSOCE/Valkyria-Rename/releases)

## v0.1.1 fixes

- Right-clicking a rename tag in **air** reliably starts the naming prompt, even when another plugin has already cancelled the underlying interaction event.
- Right-clicking a block with the tag still starts the same flow.
- Entered item names support legacy ampersand color/format codes such as `&aGreen`, `&6&lLegendary`, `&nUnderlined` and `&r`.
- Signed MiraItems keep their identity-preserving rename path while rendering the same legacy formatting.


MiraRename adds consumable two-stage item name tags to the Mira Paper server suite.

## Requirements

- Paper 1.21.11
- Java 21
- MiraItems optional, but recommended when renaming protected/signed MiraItems

## How it works

1. Give a player an Item Name Tag with `/valkyriarename give <player> [amount]`.
2. The player right-clicks the tag in the air or on a block.
3. MiraRename privately captures their next chat message as the requested item name. The message is not broadcast.
4. Legacy ampersand color/format codes are supported in the entered name, including `&0-&9`, `&a-&f`, `&k-&o` and `&r`.
5. The NAME_TAG is renamed/prepared with the rendered colored/formatted name.
6. The player places the prepared tag on their cursor and clicks it onto the item they want to rename.
7. One rename tag is consumed and the target item receives the selected display name.

Typing `cancel` instead of a name cancels the chat prompt.

Each issued rename tag carries its own hidden token ID and is intentionally non-stackable, preventing the preparation state from leaking across a stack of tags.

When MiraItems is installed, MiraRename calls MiraItems' identity-preserving rename bridge before falling back to ordinary ItemMeta renaming. This allows protected MiraItems to keep their signed identity instead of being broken by an external metadata edit.

## Commands

| Command | Permission | What it does |
| --- | --- | --- |
| `/valkyriarename give <player> [amount]` | `valkyriarename.admin` | Gives one or more Item Name Tags. |
| `/mrename give <player> [amount]` | `valkyriarename.admin` | Alias. |

## Permissions

| Permission | Default | What it does |
| --- | --- | --- |
| `valkyriarename.admin` | OP | Administrative tag issuance. |
| `valkyriarename.use` | Everyone | Allows a player to prepare and apply Item Name Tags. |

## Configuration

`config.yml` controls:

- tag material
- tag display name/lore
- maximum entered name length
- prompt/cancel/success/error messages

## Verified release

- Version: **0.1.0**
- JAR: `MiraRename-0.1.1.jar`

## Dependencies and installation

- **Required:** No mandatory plugin dependencies declared; matching Paper version and Java runtime.
- **Optional integrations:** MiraItems.
- Back up plugin data, remove old JARs, and restart after installing the appropriate release.

## Modern metadata

New tags use `valkyriarename:rename_tag`, `valkyriarename:token_id` and `valkyriarename:prepared_name`. No old item conversion or data import. The existing MiraItems Java bridge remains until the coordinated integration cleanup.
