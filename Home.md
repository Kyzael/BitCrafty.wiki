# 🎮 BitCrafty Wiki

**The complete guide to BitCraft Online's crafting visualization tool**

---

## 🌟 Welcome to BitCrafty

BitCrafty is a powerful, browser-based visualization tool designed to help **BitCraft Online** players understand, plan, and optimize the game's complex crafting systems. Built with modern web technologies and a beautiful Monokai-inspired interface, BitCrafty transforms overwhelming crafting dependencies into clear, interactive visual graphs.

> **🎯 Mission**: Simplify BitCraft's intricate crafting webs into actionable, visual knowledge that helps players craft smarter, not harder.

---

## 🚀 Quick Start

### Getting BitCrafty Running
1. **Clone the repository** or download the source code
2. **Start a local web server** (required for security):
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2  
   python -m SimpleHTTPServer 8000
   
   # Node.js (if you have live-server installed)
   npx live-server
   ```
3. **Open your browser** to `http://localhost:8000`
4. **Start exploring** the crafting universe! 🌍

### First Steps
- 🔍 **Search for items** using the search bar
- 🎛️ **Filter by professions** using the toggle buttons
- 📊 **Click nodes** to see item/craft details
- 🎯 **Double-click nodes** to focus on dependency trees
- 📝 **Queue items** for crafting calculations

---

## 📖 Core Features

### 🕸️ Interactive Graph Visualization
- **Dynamic node-edge network** showing items, crafts, and their relationships
- **Profession-colored nodes** with colorblind-friendly palette
- **Smart filtering** by profession, item search, and dependency trees
- **Smooth animations** and responsive zoom/pan controls

### 🔧 Crafting Queue & Resource Calculator
- **Add items to queue** with customizable quantities (1, 5, 10, or custom)
- **Automatic resource calculation** showing required base materials
- **Crafting path visualization** with step-by-step breakdown
- **Smart batching** to optimize craft efficiency

### 🎨 Monokai-Inspired Design
- **Dark theme** optimized for long crafting sessions
- **High contrast colors** accessible to colorblind users
- **Consistent typography** using monospace fonts
- **Smooth transitions** and hover effects

### ⌨️ Accessibility Features
- **Keyboard navigation** support
- **Screen reader compatibility**
- **High contrast ratios** meeting WCAG guidelines
- **Consistent focus indicators**

---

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

---

## 📚 User Guide

### 🎯 Navigation & Controls

#### Graph Interaction
- **Click** nodes → View item/craft details
- **Double-click** nodes → Filter to dependency subtree
- **Double-click** empty space → Clear all filters
- **Scroll** → Zoom in/out
- **Drag** → Pan around the graph

#### Profession Filtering
- **Toggle profession buttons** → Show/hide profession-specific content
- **Multiple selections** → Show items from any selected profession
- **Clear all** → Double-click empty space

#### Search & Discovery
- **Search bar** → Find items by name (fuzzy matching)
- **Item details** → Click any node to see stats and usage
- **Queue items** → Add to crafting calculator

### 📊 Crafting Queue System

#### Adding Items
1. **Click any item node** to open details panel
2. **Choose quantity**: Queue 1, Queue 5, Queue 10, or custom
3. **View calculations** automatically updated below

#### Understanding Output
- **Craft Queue** → Items you want to create
- **Required Base Resources** → Raw materials needed
- **Crafting Paths** → Step-by-step breakdown with craft selection

#### Managing Queue
- **Remove items** → Click ✕ next to any queued item
- **Clear all** → Reset entire queue
- **Adjust crafts** → Select alternative recipes per item

---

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

---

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

---

## 📋 Advanced Topics

### [Data Management](Data-Management.md)
- Entity ID system design
- Data normalization principles
- Loading and validation strategies

### [Graph Algorithms](Graph-Algorithms.md)
- Dependency traversal logic
- Circular dependency handling
- Performance optimization techniques

### [State Management](State-Management.md)
- Zustand store architecture
- Action creators and reducers
- State persistence strategies

### [UI Components](UI-Components.md)
- Component architecture
- Event handling patterns
- Styling conventions

### [Performance Optimization](Performance-Optimization.md)
- Rendering optimizations
- Memory management
- Profiling and debugging

---

## 🤝 Contributing

BitCrafty is a community-driven project! Here's how you can help:

### 🐛 Report Issues
- **Bug reports** with reproduction steps
- **Feature requests** with use case descriptions
- **Performance issues** with browser/device details

### 💻 Code Contributions
- **Follow coding standards** in [Coding Guidelines](Coding-Guidelines.md)
- **Write tests** for new functionality
- **Update documentation** for any changes

### 📊 Data Contributions
- **Verify crafting recipes** for accuracy
- **Add missing items** following data format
- **Update profession/tool requirements**

---

## 🔗 External Resources

### BitCraft Online
- **[Official Website](https://bitcraftonline.com/)**
- **[Steam Page](https://store.steampowered.com/app/1307550/BitCraft/)**
- **[Official Discord](https://discord.gg/bitcraft)**

### Technical Documentation
- **[Zustand Documentation](https://github.com/pmndrs/zustand)**
- **[vis-network API](https://visjs.github.io/vis-network/docs/network/)**
- **[Web Accessibility Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)**

---

## 📄 License & Credits

**BitCrafty** is developed as a fan project for the BitCraft Online community.

- **Code**: Open source under [MIT License](../LICENSE)
- **Game Data**: Belongs to BitCraft Online developers
- **Community**: Built by players, for players ❤️

---

*Last updated: June 27, 2025*
