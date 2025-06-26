## 🏗️ Architecture Overview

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

### 📁 Data Architecture
```
data/
├── items.json          # All craftable items
├── crafts.json         # All crafting recipes  
├── requirements.json   # Tool/profession/building needs
└── metadata/
    ├── professions.json
    ├── tools.json
    └── buildings.json
```

### 🔑 Entity ID System
All entities use a consistent ID format:
```
[entity-type]:[category]:[identifier]

Examples:
- item:grain:embergrain
- craft:cooking:berry-pie
- profession:tailoring:fiber-weaving
```

## 🎨 Design Philosophy

### Monokai Color Palette
- **Background**: `#272822` (Dark charcoal)
- **Text**: `#f8f8f2` (Off-white)
- **Accent 1**: `#f92672` (Pink/magenta)
- **Accent 2**: `#a6e22e` (Green)
- **Accent 3**: `#66d9ef` (Cyan)
- **Accent 4**: `#fd971f` (Orange)
- **Accent 5**: `#e6db74` (Yellow)

### Accessibility Principles
- **High contrast** text and UI elements
- **Colorblind-safe** profession color assignments
- **Keyboard navigation** for all interactive elements
- **Screen reader** compatibility with proper ARIA labels

## 🛠️ Technical Reference

### Performance Features
- **O(1) data lookups** using normalized object stores
- **Batch rendering updates** for smooth UI
- **Lazy loading** of graph data
- **Efficient filtering** with Set-based operations

### Browser Compatibility
- **Modern browsers** (Chrome 80+, Firefox 75+, Safari 13+)
- **ES6+ support** required
- **Local storage** for settings persistence
- **No server dependencies** - runs entirely client-side

### Development Standards
- **ES6+ JavaScript** with modern syntax
- **Separation of concerns** between data, UI, and state
- **Zustand store** as single source of truth
- **Consistent error handling** and user feedback
