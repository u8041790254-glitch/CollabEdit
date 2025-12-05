# CollabEdit - Free Collaborative Editor for Geometry Dash

A free and open-source alternative to Editor Collab, allowing multiple users to collaborate on Geometry Dash levels in real-time.

## Features

- 🔐 **User Authentication** - Secure sign up/login system
- 👥 **Real-time Collaboration** - Multiple users can edit the same level simultaneously
- 💬 **Built-in Chat** - Communicate with collaborators directly in the editor
- 🔄 **Auto-sync** - Changes are automatically synchronized across all users
- 🎨 **User Cursors** - See where other users are working in real-time
- 📊 **Session Management** - Create, join, and manage collaborative sessions
- 🆓 **Completely Free** - No subscriptions or payments required

## Installation

1. Make sure you have Geode installed
2. Download the latest `.geode` file from releases
3. Place it in your `geode/mods` folder
4. Launch Geometry Dash

## Building from Source

### Prerequisites

- CMake 3.21+
- Geode SDK
- Python 3 (for generating resources)
- C++20 compiler

### Build Steps

1. Clone the repository
2. Set GEODE_SDK environment variable
3. Generate resources:
   ```bash
   python create_resources.py
   ```
4. Build:
   ```bash
   mkdir build
   cd build
   cmake ..
   cmake --build .
   ```

## Usage

1. Click the **CollabEdit** button on the main menu
2. **Sign up** or **Login** with your email
3. **Create** a new session or **Join** an existing one
4. Click **Open Editor** to start collaborating
5. Use the **Toggle Chat** button to communicate with team members

## Configuration

Settings can be modified in Geode mod settings:
- **Auto Sync**: Enable/disable automatic synchronization
- **Show Other Cursors**: Display other users' cursor positions
- **Backend URL/Key**: Connection settings (don't change unless self-hosting)

## Self-Hosting

Want to host your own backend? The mod uses Supabase:

1. Create a Supabase project at https://supabase.com
2. Run the SQL setup from the mod documentation
3. Update the `supabase-url` and `supabase-key` in mod settings

## Technical Details

- **Backend**: Supabase (PostgreSQL + Realtime)
- **Frontend**: Geode/Cocos2d-x
- **Protocol**: REST API + WebSocket for real-time updates
- **Sync Rate**: 2 seconds (configurable)

## Roadmap

- [ ] Voice chat integration
- [ ] Level version control / history
- [ ] Permission system (owner/editor/viewer roles)
- [ ] Private sessions with passwords
- [ ] Level templates
- [ ] In-editor cursors with usernames
- [ ] Conflict resolution for simultaneous edits
- [ ] Mobile support

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests
- Improve documentation

## License

This project is open source and free to use.

## Credits

- Built with Geode SDK
- Backend powered by Supabase
- Inspired by Editor Collab

## Disclaimer

This mod is not affiliated with RobTop Games or the official Geometry Dash. Use at your own risk.