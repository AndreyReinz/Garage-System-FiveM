# VehicleSaver - Advanced Vehicle Preservation System for FiveM

![GitHub](https://img.shields.io/github/license/yourusername/vehiclesaver?color=green)
![GitHub release (latest by date)](https://img.shields.io/github/v/release/yourusername/vehiclesaver)

A sophisticated vehicle preservation system for FiveM servers that automatically saves and restores player vehicles with custom features.

## ✨ Key Features

- 🚗 **Auto-Save System** - Automatically preserves vehicle state (position, damage, modifications)
- 💾 **Persistent Storage** - Saves vehicle data between server restarts
- 🛠️ **Custom Save Triggers** - Configurable save events (on exit, engine off, etc.)
- 👨‍💻 **Admin Controls** - Manual save/restore commands available
- 📊 **Database Support** - Multiple storage options (JSON, MySQL, etc.)

## 🚀 Quick Installation

1. Download the latest release
2. Place in your `resources` folder
3. Add to `server.cfg`:
   ```lua
   ensure Garage-System-FiveM
