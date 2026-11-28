# MiraRename

Two-stage item renaming tags for Mira.

The sections below cover version-specific downloads, dependencies, commands, permissions and plugin features for the Mira server ecosystem.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraRename_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Mira-Rename/releases/download/dev-1.18.2/MiraRename_1.18.2.jar) |
| **Paper 1.21.11–26.2** | Java 21 baseline; Paper 26.2 may require Java 25 | Not published | [Check releases](https://github.com/FiveSOCE/Mira-Rename/releases) |

Install only one versioned JAR. A successful compilation is not a guarantee of in-game feature compatibility.

[Legacy source](https://github.com/FiveSOCE/Mira-Rename/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Mira-Rename) · [All releases](https://github.com/FiveSOCE/Mira-Rename/releases)

## Download

**Latest compatibility release: v0.1.2**

[**Download MiraRename-0.1.2.jar**](https://github.com/FiveSOCE/Mira-Rename/releases/download/v0.1.2/MiraRename-0.1.2.jar)

[View all releases](https://github.com/FiveSOCE/Mira-Rename/releases)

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

1. Give a player an Item Name Tag with `/mirarename give <player> [amount]`.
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
| `/mirarename give <player> [amount]` | `mirarename.admin` | Gives one or more Item Name Tags. |
| `/mrename give <player> [amount]` | `mirarename.admin` | Alias. |

## Permissions

| Permission | Default | What it does |
| --- | --- | --- |
| `mirarename.admin` | OP | Administrative tag issuance. |
| `mirarename.use` | Everyone | Allows a player to prepare and apply Item Name Tags. |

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
