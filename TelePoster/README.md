# Telegram Bot with Web Dashboard

A comprehensive Telegram bot with an integrated Flask web dashboard for monitoring and management.

## Features

### Telegram Bot
- User message forwarding to admin group
- Admin reply system with persistent mapping
- User management (ban/unban)
- Message broadcasting
- Arabic language support
- Media message handling (photos, videos, documents, etc.)
- Admin internal message filtering (messages starting with @)

### Web Dashboard
- Real-time statistics display
- User management interface
- Recent activity monitoring
- Auto-refreshing data every 30 seconds
- Responsive Arabic RTL design

## Quick Start

### 1. Install Dependencies
```bash
python install_requirements.py
```

Or manually install:
```bash
pip install python-telegram-bot==20.8
pip install flask==3.1.1
pip install flask-cors==6.0.1
```

### 2. Set Environment Variables
Set these secrets in your Replit environment:
- `BOT_TOKEN`: Your Telegram bot token from @BotFather
- `ADMIN_GROUP_ID`: The ID of your admin group

### 3. Run the Bot
```bash
python main.py
```

The bot will start both the Telegram bot and web interface on port 5000.

## File Structure

```
/
├── main.py                    # Main bot application
├── install_requirements.py    # Dependency installer
├── templates/
│   └── dashboard.html         # Web dashboard template
├── users.json                 # User registry (auto-created)
├── user_history.json          # Message history (auto-created)
├── broadcast.json             # Broadcast tracking (auto-created)
├── banlist.json              # Banned users (auto-created)
├── message_mappings.json     # Reply mappings (auto-created)
└── README.md                 # This file
```

## Admin Commands

Available in the admin group:

- `/all <message>` - Broadcast message to all users
- `/list` - Show user count
- `/ban <id> [reason]` - Ban a user
- `/unban <id>` - Unban a user
- `/banlist` - Show banned users
- `/history <id>` - Show user message history
- `/delete` - Delete a message (reply to message)
- `/delete all` - Delete last broadcast
- `/commands` - Show help

## API Endpoints

The web interface uses these API endpoints:

- `GET /` - Main dashboard
- `GET /api/stats` - Bot statistics
- `GET /api/users` - User list
- `GET /api/recent-activity` - Recent messages
- `GET /health` - Health check

## Configuration

### Environment Variables
- `BOT_TOKEN`: Telegram bot authentication token
- `ADMIN_GROUP_ID`: Designated admin group identifier

### Data Storage
All data is stored in JSON files for simplicity and portability:
- `users.json`: User registry with IDs and usernames
- `user_history.json`: Complete message history with timestamps
- `broadcast.json`: Tracking for global message distribution
- `banlist.json`: Banned user records with reasons
- `message_mappings.json`: Message ID mappings for reply functionality

## Features in Detail

### Reply System
- Persistent message mapping across bot restarts
- Supports both text and media replies
- Admin internal messages (starting with @) are filtered out

### User Management
- Automatic user registration
- Ban/unban system with reasons
- User display count customization (shows 1200 + actual count)

### Broadcasting
- Send messages to all registered users
- Track delivery success/failure
- Ability to delete last broadcast

### Web Dashboard
- Real-time monitoring of bot activity
- User statistics and management
- Recent message activity
- Arabic RTL interface design

## Troubleshooting

### Common Issues

1. **Import errors**: Run `python install_requirements.py`
2. **Bot not responding**: Check BOT_TOKEN in environment
3. **Web interface not loading**: Ensure port 5000 is available
4. **Replies not working**: Check ADMIN_GROUP_ID is correct

### Logs
Check the console output for detailed logging information about bot operations.

## Development

The bot uses:
- `python-telegram-bot` for Telegram API integration
- `Flask` for web interface
- `JSON` files for data persistence
- Threading for concurrent bot and web operations

## License

This project is for educational and personal use.