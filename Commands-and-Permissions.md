# Commands & Permissions 🛠️

Managing AutoMSG is simple and can be done entirely in-game without touching the files.

### Main Command: `/am`
*Note: All commands require the `automsg.admin` permission.*


| Command | Argument | Description |
| :--- | :--- | :--- |
| `/am help` | - | Displays the interactive help menu. |
| `/am test` | - | Instantly triggers the current announcement for all players (Checks Sound, RGB, and Webhook). |
| `/am list` | - | Shows all registered messages with their unique numerical IDs. |
| `/am add` | `<text>` | Adds a new announcement. Supports HEX codes like `#FF5555`. |
| `/am remove` | `<id>` | Deletes an announcement using the ID found in `/am list`. |
| `/am reload` | - | Hot-reloads all configs, translations, and restarts the timer. |

---

### Permissions Details

#### `automsg.admin`
*   **Description:** Grants full access to every feature of the plugin.
*   **Default:** OPs only.
*   **Note:** If using a permission plugin like LuckPerms, ensure this is set to `true` for administrators.

### Troubleshooting Commands
If `/am test` works but the automatic messages don't:
1. Check your `Settings.Interval` in `config.yml`.
2. Ensure the format is correct (e.g., `10m` for 10 minutes, not just `10`).
3. Check the console for any "Invalid Interval" warnings.
