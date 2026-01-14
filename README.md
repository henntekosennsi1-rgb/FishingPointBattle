# FishingPointBattle

[![Version](https://img.shields.io/badge/version-2.0.0-green.svg)]()
[![Minecraft](https://img.shields.io/badge/Minecraft-1.21-blue.svg)]()
[![License](https://img.shields.io/badge/license-MIT-yellow.svg)]()

Competitive fishing minigame with combo system and special items

## 🎣 Features

- **Competitive Gameplay** - Time-based fishing competition
- **Combo System** - Chain catches for multiplier bonuses
- **7 Special Items** - Strategic items to help or hinder
- **Golden Time** - 30-second 2x point periods
- **Auto Equipment** - Special fishing rods provided
- **Sign System** - Easy join/leave with signs
- **Reward System** - Emerald rewards for top 3

## 🎮 Special Items

1. **Ink Bomb** - Blind opponents (3 sec)
2. **Freeze Ball** - Freeze players (2 sec)
3. **Line Cutter** - Cut fishing lines
4. **Lucky Bait** - Guaranteed rare catch
5. **Speed Bait** - Luck II effect (30 sec)
6. **Trap Float** - Place strategic traps
7. **Fish Beacon** - 1.3x point area (45 sec)

## 📊 Combo Multipliers

- 3 Combo: 1.2x points
- 5 Combo: 1.5x points
- 7 Combo: 1.8x points
- 10 Combo: 2.0x points

## 🚀 Installation

1. Download FishingPointBattle.jar
2. Place in `/plugins/` folder
3. Restart server
4. Run `/fpb setup` wizard
5. Create join signs
6. Start playing!

## 📋 Commands

| Command | Description | Permission |
|---------|-------------|-----------|
| `/fpb help` | Show commands | fpb.play |
| `/fpb setup` | Setup wizard | fpb.admin |
| `/fpb start [time]` | Start game | fpb.admin |
| `/fpb stop` | Stop game | fpb.admin |
| `/fpb reload` | Reload config | fpb.admin |
| `/fpb status` | Game status | fpb.admin |

## ⚙️ Configuration
```yaml
game:
  default-duration: 5      # Minutes
  min-players: 2
  
combo:
  timeout-seconds: 10
  multipliers:
    3: 1.2
    5: 1.5
    7: 1.8
    10: 2.0
    
golden-time:
  duration-seconds: 30
  multiplier: 2.0
  
special-items:
  ink-bomb: 3             # Drop rate %
  freeze-ball: 3
  line-cutter: 2
  lucky-bait: 2
  speed-bait: 3
  trap-float: 2
  fish-beacon: 2
```

## 🏆 Point System

| Fish Type | Points |
|-----------|--------|
| Cod | 1 |
| Salmon | 2 |
| Pufferfish | 3 |
| Tropical Fish | 5 |
| Heart of the Sea | 15 |
| Enchanted Book | 15 |

## 🎯 How to Play

1. Join the game via sign or command
2. Wait in lobby for minimum players
3. Receive special fishing rod
4. Catch fish to earn points
5. Build combos for multipliers
6. Use special items strategically
7. Top 3 players win rewards!

## 📦 Requirements

- Paper/Spigot 1.21+
- Java 21+
- Designated fishing area with water

## 🔧 Building from Source
```bash
git clone https://github.com/henrry/FishingPointBattle.git
cd FishingPointBattle
mvn clean package
```

## 💬 Support

Discord: https://discord.gg/zYY55dzhjd

## 📄 License

This project is licensed under the MIT License.

## 👤 Author

**henrry (へんりー)**
- MattariMinecraft Server Owner/Developer
- 30+ plugins created

---

<p align="center">
Made with ❤️ for MattariMinecraft<br>
© 2024 henrry. All rights reserved.
</p>
```
