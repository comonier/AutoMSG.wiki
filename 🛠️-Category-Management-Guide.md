# 🛠️ Category Management Guide

The AutoMSG system is now fully modular. To manage announcements via commands, you must always specify the **Category Name** (the name of the `.yml` file without the extension).

### 📋 Listing Announcements
Before removing or editing, you need to know the specific ID of a message.
*   **Command:** `/am list <category>`
*   **Example:** `/am list tips`
*   **Description:** Displays all messages from the `tips.yml` file. Each message will have a numerical **ID** next to it. The category prefix will also be displayed so you can see exactly how it looks for players.

### ➕ Adding New Announcements
You can add messages with HEX colors and placeholders directly through the chat.
*   **Command:** `/am add <category> <message>`
*   **Example:** `/am add votes &bVote now at #FF5555our website!`
*   **Description:** Inserts a new message at the end of the `votes.yml` list.
*   **Pro Tip:** You do not need to type the prefix in the command; the system automatically injects the prefix configured in that category's file.

### ❌ Removing Announcements (Smart Re-indexing)
The system is intelligent: when you remove an ID, the messages below it "slide up" to fill the gap, keeping the list sequential.
*   **Command:** `/am remove <category> <id>`
*   **Example:** `/am remove rules 2`
*   **Description:** Deletes the message with ID 2 from `rules.yml`. If a message with ID 3 existed, it will automatically become the new ID 2.

### 🔄 Applying Changes
After making manual edits to files (like changing intervals or sounds) or using add/remove commands, use the reload.
*   **Command:** `/am reload`
*   **Description:** Restarts all timers, reloads language translations, and refreshes the announcement lists for all categories at once.

---

## 💡 Important Admin Tips

1.  **Available Categories:** Ensure you use the exact names: `votes`, `tips`, `links`, `rules`, `motd`, or `other`.
2.  **Modern Colors:** You can use HEX codes (e.g., `#66ff33`) in both the `/am add` command and the YAML files.
3.  **Placeholders:** Use `{player}` for the player's name and `{online_players}` for the current player count.
4.  **Permissions:** Only players with the `automsg.admin` permission (or OPs) can see Tab-Completion suggestions and execute these commands.
