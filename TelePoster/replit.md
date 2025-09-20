# Telegram Forwarding Bot

## Overview

This is a Python-based Telegram bot that serves as a communication bridge between users and administrators. Users can send messages to the bot, which forwards them to a designated admin group. The bot includes comprehensive admin controls for user management, broadcasting, and moderation.

## User Preferences

Preferred communication style: Simple, everyday language.
User count display: Show 1200 + actual users instead of real count (requested 2025-07-24)

## Recent Changes

**2025-08-07: Added Activation Keyword System**
- Implemented automatic activation responses for membership management
- When admin replies "تفعيل جديد" to user message, bot sends new member activation message
- When admin replies "تفعيل قديم" to user message, bot sends old member activation message with course details
- Streamlines membership activation process with pre-defined professional messages
- Both activation types include instructions to refresh page and re-login to website

**2025-08-05: Enhanced Message Delivery System**
- Fixed critical message mapping issues causing "Found user: None" errors
- Added comprehensive error handling for message delivery failures
- Implemented banned user filtering for broadcasts to improve success rates
- Enhanced broadcast reporting with detailed statistics and error categorization
- Added /cleanup command to remove invalid message mappings
- Improved reply system with better user validation and clear error messages
- Better handling of users who blocked the bot or deleted their accounts

**2025-08-04: Added Flask Web Dashboard**
- Integrated Flask web interface with the Telegram bot
- Real-time statistics dashboard showing user counts, messages, active conversations
- User management interface with ban status tracking
- Recent activity monitoring with auto-refresh every 30 seconds
- Arabic RTL responsive design
- Dependency management system with install_requirements.py

**2025-07-30: Added Admin Internal Message Filter**
- Messages starting with @ symbol are now filtered out from user replies
- Allows admins to discuss privately in the group without sending to users
- Example: "@admin let's discuss this" won't be forwarded to the user

**2025-07-28: Fixed Reply System Issue**
- Resolved critical bug where admin replies weren't being forwarded to users
- Root cause: Message mappings were stored in memory (bot_data) which cleared on restart
- Solution: Implemented persistent storage using message_mappings.json file
- Added enhanced logging for reply debugging
- Now replies work reliably across bot restarts

## System Architecture

### Core Architecture
- **Language**: Python 3.x
- **Framework**: python-telegram-bot library
- **Data Storage**: JSON files for persistence
- **Architecture Pattern**: Event-driven message handling
- **Deployment**: Single-process application with async/await patterns

### Key Design Decisions
1. **JSON File Storage**: Chosen for simplicity and ease of deployment without external database dependencies
2. **Telegram Bot API**: Direct integration using python-telegram-bot for reliable message handling
3. **Arabic Language Support**: UTF-8 encoding throughout for proper Arabic text display
4. **Admin Group Control**: Centralized administration through a single group ID

## Key Components

### Bot Handler System
- **CommandHandler**: Processes admin commands (`/start`, `/ban`, `/unban`, etc.)
- **MessageHandler**: Handles user message forwarding and admin replies
- **Authentication**: Group-based admin privilege system

### Data Management
- **users.json**: User registry with IDs and usernames
- **user_history.json**: Complete message history with timestamps
- **broadcast.json**: Tracking for global message distribution
- **banlist.json**: Banned user records with reasons
- **message_mappings.json**: Message ID mappings for reply functionality

### Admin Commands
- `/all <message>`: Broadcast to all users
- `/list`: Show user count
- `/ban <id> [reason]`: Ban users
- `/unban <id>`: Remove bans
- `/banlist`: View banned users
- `/history <id>`: User message history
- `/delete`: Remove specific messages
- `/cleanup`: Clean invalid message mappings
- `/commands`: Show help

### Special Reply Keywords
- `تفعيل جديد`: Sends new member activation message with full website access
- `تفعيل قديم`: Sends old member activation message with section files access only

## Data Flow

### User Message Flow
1. User sends any type of message (text, photos, videos, audio, documents, stickers, etc.) to bot
2. Bot forwards to admin group with user info and preserves original media format
3. Bot confirms receipt to user
4. Message stored in user_history.json with media type notation
5. User added to users.json if new

### Admin Response Flow
1. Admin replies to forwarded message with text or media
2. Bot identifies original user
3. Response sent back to user preserving media format
4. Interaction logged in history

### Broadcasting Flow
1. Admin uses `/all` command
2. Message sent to all registered users
3. Recipient IDs stored in broadcast.json
4. Failed deliveries handled gracefully

## External Dependencies

### Required Libraries
- `python-telegram-bot`: Core Telegram API integration
- `asyncio`: Asynchronous operation support
- `json`: Data persistence
- `logging`: Application monitoring
- `datetime`: Timestamp management

### Environment Variables
- `BOT_TOKEN`: Telegram bot authentication token
- `ADMIN_GROUP_ID`: Designated admin group identifier

## Deployment Strategy

### File Structure
```
/
├── main.py              # Main application code
├── users.json           # User registry
├── user_history.json    # Message history
├── broadcast.json       # Broadcast tracking
└── banlist.json         # Ban management
```

### Startup Process
1. Load existing JSON data files
2. Initialize bot with token
3. Register command and message handlers
4. Start polling for updates

### Error Handling
- JSON file creation if missing
- Graceful handling of API failures
- Logging for debugging and monitoring
- UTF-8 encoding for Arabic text support

### Scalability Considerations
- JSON files work for small to medium user bases
- Consider database migration for larger deployments
- Current architecture supports single-instance deployment
- Admin group provides distributed moderation capability

## Security Features

### Access Control
- Group-based admin authentication
- User ban system with persistent storage
- Message history for audit trails

### Data Protection
- Local file storage for privacy
- UTF-8 encoding for international character support
- Error handling to prevent data corruption