# 🧠 State Management

## Overview

BitCrafty uses [Zustand](https://github.com/pmndrs/zustand) for state management, providing a lightweight, predictable, and developer-friendly approach to managing application state.

## Store Architecture

### Core Store Structure
```javascript
const useStore = create((set, get) => ({
  // Data stores
  items: {},
  crafts: {},
  requirements: {},
  professions: {},
  tools: {},
  buildings: {},
  
  // Application state
  queue: [],
  selectedCrafts: {},
  graphData: null,
  
  // Actions
  loadAllData: async () => { /* ... */ },
  addToQueue: (itemId, quantity) => { /* ... */ },
  removeFromQueue: (itemId, quantity) => { /* ... */ },
  clearQueue: () => { /* ... */ },
  setSelectedCraft: (itemId, craftIndex) => { /* ... */ },
  getSelectedCraft: (itemId) => { /* ... */ }
}));
```

### Store Patterns

#### Immutable Updates
```javascript
// ✅ Correct: Create new state objects
addToQueue: (itemId, quantity = 1) => set((state) => ({
  queue: [...state.queue, { itemId, quantity }]
})),

// ❌ Incorrect: Mutate existing state
addToQueue: (itemId, quantity = 1) => {
  const state = get();
  state.queue.push({ itemId, quantity }); // Mutation!
  set(state);
}
```

#### Computed Values
```javascript
// Access other state values within actions
getSelectedCraft: (itemId) => {
  const state = get();
  return state.selectedCrafts[itemId] || 0;
},

// Calculate derived state
getTotalQueuedItems: () => {
  const { queue } = get();
  return queue.reduce((total, item) => total + item.quantity, 0);
}
```

## Data Loading

### Async Data Loading
```javascript
loadAllData: async () => {
  try {
    set({ loading: true, error: null });
    
    const [items, crafts, requirements, professions, tools, buildings] = 
      await Promise.all([
        fetch('./data/items.json').then(r => r.json()),
        fetch('./data/crafts.json').then(r => r.json()),
        fetch('./data/requirements.json').then(r => r.json()),
        fetch('./data/metadata/professions.json').then(r => r.json()),
        fetch('./data/metadata/tools.json').then(r => r.json()),
        fetch('./data/metadata/buildings.json').then(r => r.json())
      ]);
    
    // Validate data before setting
    validateDataIntegrity({ items, crafts, requirements });
    
    set({ 
      items, 
      crafts, 
      requirements, 
      professions, 
      tools, 
      buildings,
      loading: false 
    });
    
  } catch (error) {
    console.error('Failed to load data:', error);
    set({ error: error.message, loading: false });
  }
}
```

### Error Handling
```javascript
// Error state management
const useStore = create((set, get) => ({
  loading: false,
  error: null,
  
  clearError: () => set({ error: null }),
  
  setError: (message) => set({ error: message }),
  
  // Wrapper for async actions
  withErrorHandling: async (asyncFn) => {
    try {
      set({ loading: true, error: null });
      await asyncFn();
    } catch (error) {
      set({ error: error.message });
    } finally {
      set({ loading: false });
    }
  }
}));
```

## Queue Management

### Queue Operations
```javascript
// Add items to queue with quantity
addToQueue: (itemId, quantity = 1) => set((state) => {
  const existingIndex = state.queue.findIndex(item => item.itemId === itemId);
  
  if (existingIndex >= 0) {
    // Update existing item quantity
    const newQueue = [...state.queue];
    newQueue[existingIndex] = {
      ...newQueue[existingIndex],
      quantity: newQueue[existingIndex].quantity + quantity
    };
    return { queue: newQueue };
  } else {
    // Add new item to queue
    return { queue: [...state.queue, { itemId, quantity }] };
  }
}),

// Remove specific quantity from queue
removeFromQueue: (itemId, quantity = 1) => set((state) => {
  const newQueue = state.queue.reduce((acc, item) => {
    if (item.itemId === itemId) {
      const remaining = item.quantity - quantity;
      if (remaining > 0) {
        acc.push({ ...item, quantity: remaining });
      }
    } else {
      acc.push(item);
    }
    return acc;
  }, []);
  
  return { queue: newQueue };
}),

// Clear entire queue
clearQueue: () => set({ queue: [] })
```

### Queue Utilities
```javascript
// Get total quantity of specific item in queue
getQueuedQuantity: (itemId) => {
  const { queue } = get();
  const item = queue.find(item => item.itemId === itemId);
  return item ? item.quantity : 0;
},

// Get queue summary
getQueueSummary: () => {
  const { queue } = get();
  return queue.reduce((summary, item) => {
    summary[item.itemId] = (summary[item.itemId] || 0) + item.quantity;
    return summary;
  }, {});
}
```

## Craft Selection

### Selected Craft Management
```javascript
// Set selected craft for an item
setSelectedCraft: (itemId, craftIndex) => set((state) => ({
  selectedCrafts: {
    ...state.selectedCrafts,
    [itemId]: craftIndex
  }
})),

// Get selected craft index for an item
getSelectedCraft: (itemId) => {
  const state = get();
  return state.selectedCrafts[itemId] || 0;
},

// Reset all craft selections
resetCraftSelections: () => set({ selectedCrafts: {} })
```

## State Persistence

### Local Storage Integration
```javascript
// Save state to localStorage
const useStore = create(
  persist(
    (set, get) => ({
      // Store definition
    }),
    {
      name: 'bitcrafty-storage',
      getStorage: () => localStorage,
      
      // Only persist certain parts of state
      partialize: (state) => ({
        queue: state.queue,
        selectedCrafts: state.selectedCrafts
      }),
      
      // Handle state rehydration
      onRehydrateStorage: () => (state) => {
        if (state) {
          console.log('State rehydrated from localStorage');
        }
      }
    }
  )
);
```

### Session Management
```javascript
// Clear user data while keeping app data
clearUserData: () => set({
  queue: [],
  selectedCrafts: {}
}),

// Reset entire application state
resetApp: () => set({
  queue: [],
  selectedCrafts: {},
  graphData: null,
  error: null
})
```

## Performance Optimizations

### Shallow Equality Checks
```javascript
// Use shallow equality for component subscriptions
const queue = useStore(state => state.queue, shallow);
const items = useStore(state => state.items, shallow);
```

### Selective Subscriptions
```javascript
// Subscribe only to specific parts of state
const queueLength = useStore(state => state.queue.length);
const hasError = useStore(state => !!state.error);

// Custom selectors for derived state
const totalQueuedItems = useStore(state => 
  state.queue.reduce((total, item) => total + item.quantity, 0)
);
```

### Batched Updates
```javascript
// Batch multiple state updates
updateMultiple: (updates) => set((state) => ({
  ...state,
  ...updates
})),

// Transactional updates
transaction: (updateFn) => {
  const currentState = get();
  const newState = updateFn(currentState);
  set(newState);
}
```

## Development Tools

### Zustand DevTools
```javascript
const useStore = create(
  devtools(
    (set, get) => ({
      // Store definition
    }),
    {
      name: "bitcrafty-store",
      serialize: true
    }
  )
);
```

### Debug Utilities
```javascript
// Debug helpers
logState: () => {
  console.log('Current state:', get());
},

logQueue: () => {
  const { queue } = get();
  console.table(queue);
},

validateState: () => {
  const state = get();
  // Add validation logic
  return validateStateStructure(state);
}
```

## Best Practices

### Action Design
1. **Keep actions pure** - no side effects outside of state updates
2. **Use descriptive names** - actions should clearly indicate intent
3. **Handle errors gracefully** - wrap async actions in try-catch
4. **Batch related updates** - avoid multiple `set` calls for related changes

### State Structure
1. **Normalize data** - use objects with IDs as keys for O(1) access
2. **Separate concerns** - keep UI state separate from data state
3. **Avoid deep nesting** - flatten state structure when possible
4. **Use computed values** - derive state rather than storing duplicates

### Performance
1. **Use selectors** - subscribe only to needed state slices
2. **Implement shallow equality** - prevent unnecessary re-renders
3. **Batch updates** - combine related state changes
4. **Lazy initialization** - load data only when needed

---

*See also: [Data Management](Data-Management.md), [Performance Optimization](Performance-Optimization.md)*
