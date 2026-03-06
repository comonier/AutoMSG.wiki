# Configuration

Inside `config.yml`, you can define how often the messages appear.

### Time Units

| Unit | Description | Example |
| :--- | :--- | :--- |
| **s** | Seconds | `30s` |
| **m** | Minutes | `5m` |
| **h** | Hours | `1h` |
| **d** | Days | `1d` |

### Settings Example
```yaml
Settings:
  Interval: 5m       # Every 5 minutes
  Language: en       # Loads messages_en.yml
  EnableSound: true  # Happy Villager sound on broadcast
