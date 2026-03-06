---

### 4. Discord Webhook Setup (Integração)
```markdown
# Discord Webhook Integration

AutoMSG can mirror your in-game announcements to a Discord channel.

### How to setup:
1. Go to your Discord Server Settings -> Integrations.
2. Click **Webhooks** -> New Webhook.
3. Copy the **Webhook URL**.
4. Open `config.yml` in your server.
5. Paste the URL in the `DiscordWebhook` field:
   `DiscordWebhook: "https://discord.com..."`
6. Run `/am reload` in-game.

*Note: Colors are stripped from the Discord message to keep it clean.*