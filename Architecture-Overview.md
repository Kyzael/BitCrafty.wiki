## 🎨 Design Philosophy

### Accessibility Principles
- **High contrast** text and UI elements
- **Colorblind-safe** profession color assignments
- **Keyboard navigation** for all interactive elements

### 🧠 Modern State Management
- **[Zustand](https://github.com/pmndrs/zustand)** for predictable state management
- **Normalized data structure** with O(1) lookups
- **Async data loading** with graceful error handling
- **Persistent queue state** across sessions

### 📊 Visualization Engine
- **[vis-network](https://github.com/visjs/vis-network)** for graph rendering
- **Custom node styling** with profession-specific colors
- **Edge highlighting** for input/output relationships
- **Performance optimizations** for large datasets

## File Structure & Organization
```
├── main.js                    # Application entry point
├── lib/
│   ├── common.js             # Constants, utilities, DOM helpers
│   └── store-helpers.js      # Data access patterns
└── components/
    ├── ui.js                 # Sidebar, search, item details
    ├── graph.js              # Network visualization
    ├── crafting.js           # Queue management, resource calculation
    └── filters.js            # Profession and dependency filtering
```

- **Entry Point:** `main.js` initializes all components in correct order
- **Common Libraries:** Shared constants, utilities, and data access patterns in `lib/`
- **Components:** Feature-focused modules in `components/` directory
- **Clean Imports:** Use ES6 imports/exports, import only what's needed

## � Data Structure & Management

BitCrafty uses a **normalized, modular data architecture** with globally unique namespaced IDs for all entities. This approach ensures data integrity, enables efficient lookups, and supports scalable development.

### Data Organization
```
/data
  items.json              ← Core game items (58 items)
  crafts.json             ← All crafting recipes (38 crafts)
  requirements.json       ← Tool/profession/building requirements (14 requirements)
  metadata/
    professions.json      ← Profession definitions with colors (10 professions)
    tools.json            ← Available tools metadata
    buildings.json        ← Building definitions
```

### ID Format Standard
All entities use the pattern: `[entity-type]:[category]:[identifier]`

**Examples:**
- Items: `item:farming:embergrain`, `item:tailoring:cloth-tarp`
- Crafts: `craft:cooking:berry-pie`, `craft:forestry:wood-log`
- Requirements: `requirement:tailoring:basic-loom`, `requirement:fishing:basic-tools`
- Professions: `profession:tailoring`, `profession:cooking`

### Key Benefits
- **O(1) lookups** using normalized Record<string, Entity> maps
- **Globally unique IDs** prevent collisions and enable data merging
- **Human-readable** identifiers for debugging and development
- **Graph-compatible** IDs work seamlessly with vis-network
- **Validation-ready** structure supports comprehensive data integrity testing

For complete data format specifications, see the [Data Directory README](https://github.com/Kyzael/BitCrafty/blob/main/data/README.md)
