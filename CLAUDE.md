# Zombicide 2nd Edition MCP Server

## General Information

- **Project name**: zombicide-2e-mcp
- **GitHub repository**: https://github.com/mbagur/zombicide-2e-mcp
- **Description**: A comprehensive MCP (Model Context Protocol) server for Zombicide 2nd Edition board game
- **Technology Stack**: Python
- **Data Source**: Manual data entry/JSON files

## Project Purpose

This MCP server provides a comprehensive game assistant for Zombicide 2nd Edition, including:
- Game rules and mechanics lookup
- Campaign and scenario management
- Character and equipment tracking
- Game state management and progression

## Workflow Guidelines

⚠️ **Important**: Always make the user review changes before committing and pushing

### Development Process
1. Discuss and plan features before implementation
2. Show code changes for review
3. Wait for user approval
4. Commit with clear, descriptive messages
5. Push to GitHub after confirmation

## Project Structure (Planned)

```
zombicide-2e-mcp/
├── src/
│   ├── server.py              # Main MCP server implementation
│   ├── handlers/              # Request handlers
│   ├── models/                # Data models for game entities
│   └── utils/                 # Helper functions
├── data/
│   ├── characters.json        # Character definitions
│   ├── equipment.json         # Equipment and weapons
│   ├── enemies.json           # Zombie types and spawns
│   ├── scenarios.json         # Scenario data
│   └── rules.json             # Game rules reference
├── tests/                     # Unit and integration tests
├── docs/                      # Documentation
├── requirements.txt           # Python dependencies
├── README.md                  # User-facing documentation
├── CLAUDE.md                  # AI assistant context (this file)
└── .gitignore
```

## MCP Server Implementation Notes

### Core Capabilities
- **Tools**: Expose game data queries, state management, rule lookups
- **Resources**: Provide access to game data (characters, equipment, scenarios)
- **Prompts**: Offer game master assistance and rule clarifications

### Key MCP Tools to Implement
1. `search_rules` - Look up game rules and mechanics
2. `get_character` - Retrieve character stats and abilities
3. `get_equipment` - Get equipment/weapon details
4. `generate_team` - Generate a tailored team for a group of players
4. `manage_campaign` - Track campaign progress
6. `spawn_zombies` - Determine zombie spawns

## Game Context: Zombicide 2nd Edition

### Core Mechanics
- Cooperative survival horror board game
- 1-6 players control survivors fighting zombies
- Experience-based progression system
- Noise and activation mechanics
- Equipment and weapon management
- Scenario-based gameplay

### Key Game Elements to Track
- **Survivors**: Skills, experience level, inventory, wounds
- **Zombies**: Types (Walkers, Runners, Fatties, Abominations), spawn zones
- **Equipment**: Weapons, items, search deck
- **Game State**: Noise tokens, objectives, turn order
- **Experience Levels**: Blue → Yellow → Orange → Red

## Development Guidelines

### Code Style
- Follow PEP 8 for Python code
- Use type hints for function parameters and returns
- Write docstrings for all public functions and classes
- Keep functions focused and single-purpose

### Testing
- Write unit tests for data models and utilities
- Create integration tests for MCP tools
- Mock external dependencies
- Aim for >80% code coverage

### Documentation
- Keep README.md user-friendly for end users
- Document all MCP tools in docs/
- Update CLAUDE.md with architectural decisions
- Comment complex game logic

### Git Practices
- Use conventional commits (feat:, fix:, docs:, etc.)
- Create feature branches for new capabilities
- Write meaningful commit messages
- Keep commits atomic and focused

## Data Format Standards

### JSON Structure
- Use consistent naming (snake_case for keys)
- Include metadata (version, last_updated)
- Validate against schemas
- Keep data files modular and manageable

### Example Character Data Structure
```json
{
  "id": "survivor_001",
  "name": "Amy",
  "hp": 3,
  "special": [],
  "skills": [
    "blue": [ "+1 free Move Action"],
    "yellow": ["+1 Action"],
    "orange": ["+1 free melee action","+1 free ranged action"],
    "red": ["+1 die: combat", "+1 to dice roll: combat", "medic"],
  ]
}
```

## Future Enhancements



## Resources

### Official References
- Zombicide 2nd Edition Rulebook
- Official FAQ and Errata
- Expansion rulebooks

### MCP Documentation
- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)

## Notes for Claude

- This is a board game assistant project, not a video game
- Zombicide has specific rule interactions that must be respected
- Balance automation with keeping the human experience engaging
- Prioritize accuracy of game rules over feature completeness
- Consider edge cases in rule interactions