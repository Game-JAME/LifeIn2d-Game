# LifeIn2d

A 2D action-adventure game built with Unity where players navigate through dynamic environments, manage resources, engage in combat, and survive encounters with enemies and bosses.

## Overview

LifeIn2d is an engaging 2D game that combines exploration, combat, and resource management. Players control a character navigating through tilemap-based worlds, battling enemies, collecting coins, consuming food items, and discovering interactive dialogue sequences. The game features multiple enemy types, a challenging boss system, and various gameplay mechanics designed for an immersive experience.

## Features

### Core Gameplay
- **Character Movement**: Smooth 2D character controller with responsive input handling
- **Combat System**: Engage enemies with bullet-based projectile mechanics
- **Enemy Variety**: Multiple enemy types with individual AI behaviors and spawning systems
- **Boss Encounters**: Challenging boss battles that test player skills
- **Resource Collection**: Collect coins for scoring and progression

### Mechanics
- **Food System**: Consume food items to maintain health and survival
- **Dialogue System**: Interactive dialogue sequences with NPCs and story progression
- **Animation System**: Smooth sprite-based animations for player, enemies, and interactions
- **Sound Design**: Background music and sound effects for immersive audio experience
- **Tilemap-Based Levels**: Structured level design using tilemap assets

### Audio & Visuals
- **Animated Sprite System**: Fluid character and enemy animations
- **Background Music**: Atmospheric soundtrack for gameplay
- **Sound Effects**: Audio feedback for coins, shooting, and interactions
- **Sprite Assets**: Professional free animated warrior character assets included

## Project Structure

```
lifeIn2d/
├── Assets/
│   ├── Animation/              # Sprite animations
│   ├── Image/                  # Game sprites and textures
│   ├── Music/                  # Background music files
│   ├── Object/                 # Game object prefabs
│   ├── Scenes/                 # Game scenes and levels
│   ├── Scripts/                # Core game logic
│   │   ├── Boss.cs             # Boss enemy behavior
│   │   ├── Bullet.cs           # Projectile mechanics
│   │   ├── Coin.cs             # Coin collection system
│   │   ├── DialogueBase.cs     # Dialogue system foundation
│   │   ├── DialogueHolder.cs   # Dialogue management
│   │   ├── DialogueLine.cs     # Individual dialogue entries
│   │   ├── EnemiesAnimator.cs  # Enemy animation controller
│   │   ├── Enemy.cs            # Basic enemy behavior
│   │   ├── EnemySpawner.cs     # Enemy generation system
│   │   ├── Food.cs             # Food item mechanics
│   │   ├── GameManager.cs      # Game state management
│   │   ├── Health.cs           # Health/damage system
│   │   ├── Player.cs           # Player character controller
│   │   └── [Other systems]     # Additional game systems
│   ├── Tilemap/                # Tilemap data and configuration
│   └── Plugins/                # External dependencies
├── ProjectSettings/            # Unity project configuration
└── README.md                   # This file
```

## Game Systems

### Player System
The player controls a character capable of movement and shooting. The Player script handles input, movement direction, and interaction with the game world.

### Enemy System
- **Basic Enemies**: Standard enemy behavior with movement and attack patterns
- **Enemy Spawner**: Manages procedural or wave-based enemy generation
- **Enemy Animator**: Handles smooth sprite animations for all enemy types

### Combat System
- **Bullets**: Projectile-based combat where bullets have collision detection and damage properties
- **Boss Encounters**: Special enemy type with unique attack patterns and higher difficulty
- **Health System**: Characters track health and can take damage from enemy attacks

### Progression System
- **Coins**: Collectible currency for scoring
- **Food**: Consumable items for health restoration or special effects
- **Dialogue Events**: Story progression through NPC interactions

### UI & Feedback
- **Dialogue System**: Text-based conversations with NPCs
- **Game Manager**: Handles game state, pausing, and scene management

## Getting Started

### Prerequisites
- Unity 2020.3 LTS or higher (recommended)
- .NET Framework support
- C# development knowledge for modifications

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Game-JAME/LifeIn2d-Game.git
   cd LifeIn2d-Game/lifeIn2d
   ```

2. **Open in Unity**
   - Launch Unity Hub
   - Click "Open Project"
   - Navigate to the `lifeIn2d` folder
   - Unity will load all project settings and assets

3. **Verify Assets**
   - Check that all sprites load correctly in the Asset folder
   - Verify that scenes are accessible from the Scenes folder
   - Ensure music files are loaded in the Audio sections

4. **Play the Game**
   - Open the main scene from `Assets/Scenes/`
   - Press Play in the Unity Editor
   - Use keyboard/controller input to interact with the game

## Controls

**Default Input Mapping:**
- **Movement**: Arrow Keys or WASD
- **Shoot**: Space or Left Mouse Button
- **Interact**: E (for dialogue/objects)
- **Pause**: ESC

*Note: Input mappings can be customized in the Unity Input Manager*

## Development

### Key Scripts Overview

#### Player.cs
Handles player character movement, input processing, and interaction with the environment.

#### Enemy.cs & Boss.cs
Manage enemy behavior, AI pathfinding, and attack patterns. Boss.cs extends enemy functionality for more complex behaviors.

#### EnemySpawner.cs
Controls enemy spawning mechanics, including spawn points, wave management, and difficulty scaling.

#### GameManager.cs
Manages overall game state including scene transitions, game pause/resume, and core game events.

#### DialogueSystem (DialogueBase.cs, DialogueHolder.cs, DialogueLine.cs)
Handles NPC conversations, branching dialogue options, and story progression.

#### CombatSystem (Bullet.cs, Health.cs)
Manages projectile mechanics, collision detection, and character/enemy health tracking.

### Code Style
- **Language**: C#
- **Framework**: Unity Game Engine
- **Architecture**: Component-based (following Unity patterns)

### Extending the Game

**Adding New Enemies:**
1. Create a new script inheriting from `Enemy.cs`
2. Override the attack and movement methods
3. Create prefab in `Assets/Object/`
4. Register in `EnemySpawner.cs`

**Creating New Scenes:**
1. Create a new scene in `Assets/Scenes/`
2. Add necessary prefabs (Player, Enemies, UI)
3. Configure tilemap and environment
4. Update scene navigation in `GameManager.cs`

**Adding Dialogue:**
1. Create dialogue entries using the `DialogueLine.cs` system
2. Configure in `DialogueHolder.cs`
3. Trigger via `DialogueBase.cs` events

## Technologies Used

- **Game Engine**: Unity 2020.3+
- **Programming Language**: C#
- **Graphics**: 2D Sprites and Animations
- **Physics**: Unity 2D Physics Engine
- **Audio**: Unity Audio System
- **Version Control**: Git

## Asset Credits

- **Free Animated Warrior Sprite**: Included in Assets folder (free asset)
- **Tilemap Assets**: Community sourced and custom created
- **Music & SFX**: Royalty-free or custom composition

## Known Issues & Limitations

- Performance may vary on lower-end devices
- Enemy pathfinding uses basic navigation (can be improved with A*)
- Dialogue system is text-based (no voice acting)
- Limited number of enemy types (can be expanded)

## Future Enhancements

- [ ] Procedural level generation
- [ ] Advanced AI pathfinding (A* algorithm)
- [ ] Power-ups and special abilities
- [ ] Multiple character skins and customization
- [ ] Leaderboard system
- [ ] Mobile touch controls
- [ ] Online multiplayer support
- [ ] Advanced particle effects
- [ ] Inventory system
- [ ] Quest/mission system

## Contributing

Contributions are welcome! If you'd like to contribute to LifeIn2d:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Contribution Guidelines
- Follow the existing code style and naming conventions
- Add comments for complex logic
- Test thoroughly before submitting
- Update documentation if adding new features
- Ensure no breaking changes to existing systems

## License

This project is provided as-is. Check the repository for specific license details.

## Team

**Contributors:**
- Jebasingh Sunderson (Project Lead)
- Akhilan Y
- Salomão Gouveia Santos

## Support & Community

For issues, questions, or suggestions:
- **Issues**: Report bugs via the GitHub Issues tab
- **Discussions**: Share ideas in GitHub Discussions
- **Contact**: Reach out to the team via the repository

## Changelog

### Version 1.0 (Current)
- Core gameplay mechanics implemented
- Enemy system with spawning
- Boss encounters
- Dialogue system
- Coin collection
- Food mechanics
- Sound and music integration
- Multiple levels/scenes

### Bug Fixes (Latest)
- Fixed enemy shooting animation issues
- Optimized scene loading
- Fixed "cut scene to main scene" lag
- Various UI improvements

## Roadmap

- **Q1 2024**: Polish and bug fixes
- **Q2 2024**: Advanced AI and enemy types
- **Q3 2024**: New levels and content
- **Q4 2024**: Mobile optimization and release

---

**Last Updated**: 2023
**Repository**: https://github.com/Game-JAME/LifeIn2d-Game
