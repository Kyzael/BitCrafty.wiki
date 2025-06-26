# 📊 Data Management

## Overview

BitCrafty uses a sophisticated data management system designed for performance, maintainability, and extensibility. The system is built around normalized data structures with a consistent entity ID format.

## Entity ID System

### Format
All entities use the standardized format:
```
[entity-type]:[category]:[identifier]
```

### Components
- **entity-type**: Primary classification (`item`, `craft`, `requirement`, etc.)
- **category**: Logical grouping or profession (`grain`, `tailoring`, `cooking`)
- **identifier**: Unique name within the category (`embergrain`, `rough-spool`)

### Examples
```javascript
// Items
"item:grain:embergrain"
"item:wood:rough-trunk"
"item:fiber:wispweave-rough"

// Crafts
"craft:cooking:berry-pie"
"craft:tailoring:rough-spool"
"craft:woodworking:plank-basic"

// Requirements
"requirement:tailoring:basic-tools"
"requirement:cooking:fire-setup"
```

## Data Structure

### File Organization
```
data/
├── items.json          # Core game items with properties
├── crafts.json         # Crafting recipes with inputs/outputs
├── requirements.json   # Tool, profession, building needs
└── metadata/
    ├── professions.json    # Available professions
    ├── tools.json         # Available tools
    └── buildings.json     # Available buildings
```

### Data Normalization

#### Items (items.json)
```javascript
{
  "item:grain:embergrain": {
    "id": "item:grain:embergrain",
    "name": "Embergrain",
    "tier": 1,
    "rank": "Common",
    "category": "grain"
  }
}
```

#### Crafts (crafts.json)
```javascript
{
  "craft:cooking:berry-pie": {
    "id": "craft:cooking:berry-pie",
    "name": "Berry Pie",
    "materials": [
      {"item": "item:grain:embergrain", "quantity": "2-3"},
      {"item": "item:fruit:starbulb", "quantity": "1"}
    ],
    "outputs": [
      {"item": "item:food:berry-pie", "quantity": "1"}
    ],
    "requirement": "requirement:cooking:basic-fire"
  }
}
```

#### Requirements (requirements.json)
```javascript
{
  "requirement:cooking:basic-fire": {
    "id": "requirement:cooking:basic-fire",
    "profession": {
      "name": "profession:cooking:general",
      "level": 1
    },
    "tool": {
      "name": "tool:cooking:basic-pot",
      "level": 1
    },
    "building": {
      "name": "building:cooking:campfire",
      "level": 1
    }
  }
}
```

## Loading Strategy

### Async Data Loading
```javascript
async function loadAllData() {
  try {
    const [items, crafts, requirements, professions, tools, buildings] = 
      await Promise.all([
        fetch('./data/items.json').then(r => r.json()),
        fetch('./data/crafts.json').then(r => r.json()),
        fetch('./data/requirements.json').then(r => r.json()),
        fetch('./data/metadata/professions.json').then(r => r.json()),
        fetch('./data/metadata/tools.json').then(r => r.json()),
        fetch('./data/metadata/buildings.json').then(r => r.json())
      ]);
    
    // Store in Zustand store for O(1) access
    set({ items, crafts, requirements, professions, tools, buildings });
  } catch (error) {
    console.error('Failed to load data:', error);
  }
}
```

### Validation

#### ID Format Validation
```javascript
function validateEntityId(id) {
  const pattern = /^[a-z]+:[a-z-]+:[a-z-]+$/;
  return pattern.test(id);
}
```

#### Reference Validation
```javascript
function validateCraftReferences(crafts, items, requirements) {
  Object.values(crafts).forEach(craft => {
    // Validate material references
    craft.materials?.forEach(material => {
      if (!items[material.item]) {
        console.warn(`Invalid item reference: ${material.item}`);
      }
    });
    
    // Validate requirement references
    if (craft.requirement && !requirements[craft.requirement]) {
      console.warn(`Invalid requirement reference: ${craft.requirement}`);
    }
  });
}
```

## Performance Optimizations

### O(1) Lookups
All data is stored as objects with entity IDs as keys, enabling constant-time lookups:

```javascript
// Fast item lookup
const item = store.getState().items[itemId];

// Fast craft lookup
const craft = store.getState().crafts[craftId];
```

### Cached Relationships
```javascript
// Cache crafts by output item for efficiency
const craftsByOutput = new Map();
Object.values(crafts).forEach(craft => {
  craft.outputs?.forEach(output => {
    if (!craftsByOutput.has(output.item)) {
      craftsByOutput.set(output.item, []);
    }
    craftsByOutput.get(output.item).push(craft);
  });
});
```

### Batch Operations
```javascript
// Batch update graph nodes for performance
const nodeUpdates = [];
nodes.forEach(node => {
  nodeUpdates.push({
    id: node.id,
    hidden: shouldHideNode(node)
  });
});
nodes.update(nodeUpdates); // Single batch update
```

## Base Resource Handling

### Base Craft Items
Items that should not be crafted further are defined in a Set:

```javascript
const BASE_CRAFT_ITEMS = new Set([
  'item:grain:embergrain',
  'item:starbulb:basic', 
  'item:wispweave:filament-rough'
]);
```

### Base Resource Detection
```javascript
function isBaseResource(itemId) {
  return BASE_CRAFT_ITEMS.has(itemId) || 
         getCraftsByOutputId(itemId).length === 0;
}
```

## Error Handling

### Graceful Degradation
```javascript
function getItemById(id) {
  const item = store.getState().items[id];
  if (!item) {
    console.warn(`Item not found: ${id}`);
    return { id, name: 'Unknown Item', tier: 0, rank: 'Unknown' };
  }
  return item;
}
```

### Data Integrity Checks
```javascript
function validateDataIntegrity() {
  const { items, crafts, requirements } = store.getState();
  
  // Check for orphaned references
  Object.values(crafts).forEach(craft => {
    craft.materials?.forEach(material => {
      if (!items[material.item]) {
        console.error(`Orphaned item reference: ${material.item} in craft ${craft.id}`);
      }
    });
  });
}
```

## Migration Support

### Data Format Versioning
```javascript
const DATA_VERSION = "2.0";

function migrateDataIfNeeded(data) {
  if (data.version !== DATA_VERSION) {
    console.log(`Migrating data from ${data.version} to ${DATA_VERSION}`);
    return migrateData(data);
  }
  return data;
}
```

### Backward Compatibility
The system maintains compatibility with older data formats through migration functions that transform legacy structures to the current normalized format.

## Best Practices

1. **Always validate IDs** before using them in lookups
2. **Use batch operations** for multiple updates
3. **Cache expensive calculations** like relationship maps
4. **Handle missing data gracefully** with fallbacks
5. **Validate data integrity** on load
6. **Use typed interfaces** when adding TypeScript support

---

*See also: [Graph Algorithms](Graph-Algorithms.md), [State Management](State-Management.md)*
