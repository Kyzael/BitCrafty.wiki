# 🎨 UI Components

## Overview

BitCrafty's UI is built with vanilla JavaScript, HTML5, and CSS3, following modern component patterns and accessibility best practices. The design uses a Monokai-inspired color palette for a cohesive, developer-friendly experience.

## Component Architecture

### Component Structure
```javascript
// Component creation pattern
function createComponent(container, options = {}) {
  const element = document.createElement('div');
  element.className = 'component-name';
  
  // Initialize component state
  const state = { ...defaultState, ...options };
  
  // Render method
  function render() {
    element.innerHTML = generateHTML(state);
    attachEventListeners();
  }
  
  // Event handling
  function attachEventListeners() {
    // Add event listeners
  }
  
  // Public API
  return {
    element,
    render,
    update: (newState) => {
      Object.assign(state, newState);
      render();
    },
    destroy: () => {
      element.remove();
    }
  };
}
```

## Core Components

### Graph Network Container
```javascript
// Network visualization container
function createNetworkContainer() {
  const container = document.getElementById('network');
  
  const networkOptions = {
    nodes: {
      shape: 'box',
      margin: 8,
      font: {
        face: 'Courier New',
        size: 11,
        color: '#f8f8f2'
      },
      borderWidth: 2,
      borderWidthSelected: 3
    },
    edges: {
      font: {
        face: 'Courier New',
        size: 10,
        strokeWidth: 0,
        color: '#f8f8f2'
      },
      arrows: { to: { enabled: true, scaleFactor: 0.8 } },
      smooth: { type: 'cubicBezier', forceDirection: 'horizontal' }
    },
    physics: {
      enabled: true,
      hierarchicalRepulsion: {
        centralGravity: 0.3,
        springLength: 200,
        springConstant: 0.05,
        nodeDistance: 150,
        damping: 0.09
      }
    }
  };
  
  return new vis.Network(container, { nodes: [], edges: [] }, networkOptions);
}
```

### Item Details Panel
```javascript
function createItemDetailsPanel() {
  const panel = document.getElementById('item-details');
  
  function showItemDetails(id) {
    const entityType = id.split(':')[0];
    
    if (entityType === 'item') {
      renderItemDetails(id);
    } else if (entityType === 'craft') {
      renderCraftDetails(id);
    }
    
    panel.classList.add('active');
  }
  
  function renderItemDetails(itemId) {
    const item = getItemById(itemId);
    const usedInCount = calculateUsageCount(itemId);
    
    panel.innerHTML = `
      <div class="details-container">
        <h2 class="item-title">${item.name}</h2>
        <div class="item-stats">
          <span class="tier">Tier: ${item.tier}</span>
          <span class="rank">Rank: ${item.rank}</span>
        </div>
        <p class="usage-info">Used in ${usedInCount} recipes</p>
        <div class="action-buttons">
          ${createQueueButtons(itemId)}
          ${createNavigationButton(itemId)}
        </div>
      </div>
    `;
    
    attachDetailsPanelEvents(itemId);
  }
  
  return { showItemDetails, hide: () => panel.classList.remove('active') };
}
```

### Profession Filter Toggles
```javascript
function createProfessionFilters(container) {
  const professions = store.getState().professions;
  const colors = getProfessionColors();
  
  function render() {
    container.innerHTML = Object.values(professions)
      .map(prof => createToggleButton(prof, colors[prof.id]))
      .join('');
    
    attachToggleEvents();
  }
  
  function createToggleButton(profession, color) {
    return `
      <div class="prof-filter-toggle" 
           data-profession="${profession.id}" 
           data-active="true"
           style="background-color: ${color};">
        <span class="prof-name">${profession.name}</span>
      </div>
    `;
  }
  
  function attachToggleEvents() {
    container.querySelectorAll('.prof-filter-toggle').forEach(toggle => {
      toggle.addEventListener('click', handleToggleClick);
    });
  }
  
  function handleToggleClick(event) {
    const toggle = event.currentTarget;
    const isActive = toggle.getAttribute('data-active') === 'true';
    
    toggle.setAttribute('data-active', !isActive);
    toggle.style.opacity = isActive ? '0.4' : '1';
    toggle.style.filter = isActive ? 'grayscale(100%)' : 'none';
    
    applyProfessionFilters();
  }
  
  return { render };
}
```

### Search Component
```javascript
function createSearchComponent(container) {
  const input = document.createElement('input');
  input.type = 'text';
  input.placeholder = 'Search item name...';
  input.className = 'item-search';
  
  let searchTimeout;
  
  input.addEventListener('input', (e) => {
    clearTimeout(searchTimeout);
    searchTimeout = setTimeout(() => {
      handleSearch(e.target.value.trim().toLowerCase());
    }, 300); // Debounce search
  });
  
  function handleSearch(query) {
    if (!query) {
      clearSearchHighlights();
      return;
    }
    
    const items = store.getState().items;
    const matches = Object.values(items).filter(item =>
      item.name.toLowerCase().includes(query)
    );
    
    highlightSearchResults(matches.map(item => item.id));
  }
  
  container.appendChild(input);
  return { clear: () => input.value = '' };
}
```

### Queue Management
```javascript
function createQueueComponent(container) {
  function render() {
    const queue = store.getState().queue;
    
    if (queue.length === 0) {
      renderEmptyQueue();
      return;
    }
    
    const queueSummary = getQueueSummary(queue);
    renderQueueItems(queueSummary);
    renderResourceSummary();
    renderCraftingPaths();
  }
  
  function renderQueueItems(queueSummary) {
    const queueContainer = document.getElementById('craft-queue');
    
    queueContainer.innerHTML = `
      <div class="queue-container">
        <h3 class="queue-title">Craft Queue</h3>
        <ul class="queue-list">
          ${Object.entries(queueSummary)
            .map(([id, qty]) => createQueueItem(id, qty))
            .join('')}
        </ul>
        <button class="clear-all-btn" onclick="clearQueue()">Clear All</button>
      </div>
    `;
    
    attachQueueEvents();
  }
  
  function createQueueItem(itemId, quantity) {
    const item = getItemById(itemId);
    
    return `
      <li class="queue-item">
        <span class="item-info">${item.name} x${quantity}</span>
        <button class="remove-btn" data-itemid="${itemId}">✕</button>
      </li>
    `;
  }
  
  return { render };
}
```

## Styling System

### CSS Variables (Monokai Theme)
```css
:root {
  /* Monokai Color Palette */
  --color-bg-primary: #272822;
  --color-bg-secondary: #1e1f1c;
  --color-text-primary: #f8f8f2;
  --color-text-secondary: #75715e;
  
  --color-accent-pink: #f92672;
  --color-accent-green: #a6e22e;
  --color-accent-cyan: #66d9ef;
  --color-accent-orange: #fd971f;
  --color-accent-yellow: #e6db74;
  
  /* Spacing */
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;
  
  /* Typography */
  --font-family-mono: 'Courier New', monospace;
  --font-size-sm: 0.8em;
  --font-size-md: 1em;
  --font-size-lg: 1.2em;
  --font-size-xl: 1.5em;
}
```

### Component Styles
```css
/* Button Components */
.btn {
  font-family: var(--font-family-mono);
  border: 1.5px solid;
  border-radius: 3px;
  padding: 6px 16px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.2s;
  background: var(--color-bg-primary);
}

.btn-primary {
  color: var(--color-accent-pink);
  border-color: var(--color-accent-pink);
}

.btn-primary:hover {
  background: var(--color-accent-pink);
  color: var(--color-bg-primary);
}

/* Panel Components */
.panel {
  background: var(--color-bg-primary);
  color: var(--color-text-primary);
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.25);
  padding: var(--spacing-lg);
  margin: var(--spacing-md) auto;
  max-width: 600px;
}

.panel-title {
  color: var(--color-accent-pink);
  margin-top: 0;
  font-size: var(--font-size-lg);
}

/* Filter Toggles */
.prof-filter-toggle {
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.3s ease;
  text-align: center;
  border: 2px solid transparent;
}

.prof-filter-toggle:hover {
  border-color: var(--color-text-primary);
  transform: translateY(-1px);
}

.prof-filter-toggle[data-active="false"] {
  opacity: 0.4;
  filter: grayscale(100%);
}
```

## Event Handling

### Event Delegation Pattern
```javascript
// Centralized event handling
function setupEventDelegation() {
  document.addEventListener('click', (e) => {
    const target = e.target;
    
    if (target.matches('.queue-btn')) {
      handleQueueButton(target);
    } else if (target.matches('.remove-btn')) {
      handleRemoveButton(target);
    } else if (target.matches('.prof-filter-toggle')) {
      handleProfessionToggle(target);
    }
  });
  
  document.addEventListener('input', (e) => {
    if (e.target.matches('.item-search')) {
      handleSearchInput(e.target);
    }
  });
}
```

### Custom Events
```javascript
// Custom event system for component communication
function createCustomEvent(name, detail) {
  return new CustomEvent(name, { detail, bubbles: true });
}

// Dispatch events
element.dispatchEvent(createCustomEvent('item:selected', { itemId }));
element.dispatchEvent(createCustomEvent('queue:updated', { queue }));

// Listen for events
document.addEventListener('item:selected', (e) => {
  showItemDetails(e.detail.itemId);
});
```

## Accessibility Features

### ARIA Labels and Roles
```javascript
function createAccessibleButton(text, action) {
  const button = document.createElement('button');
  button.textContent = text;
  button.setAttribute('aria-label', `${text} - ${action}`);
  button.setAttribute('role', 'button');
  button.setAttribute('tabindex', '0');
  
  return button;
}
```

### Keyboard Navigation
```javascript
function setupKeyboardNavigation() {
  document.addEventListener('keydown', (e) => {
    switch (e.key) {
      case 'Escape':
        clearItemDetails();
        break;
      case 'Enter':
        if (e.target.matches('.prof-filter-toggle')) {
          e.target.click();
        }
        break;
      case '/':
        e.preventDefault();
        document.querySelector('.item-search').focus();
        break;
    }
  });
}
```

### Focus Management
```javascript
function manageFocus() {
  // Trap focus within modals
  function trapFocus(element) {
    const focusableElements = element.querySelectorAll(
      'button, input, select, textarea, [tabindex]:not([tabindex="-1"])'
    );
    
    const firstElement = focusableElements[0];
    const lastElement = focusableElements[focusableElements.length - 1];
    
    element.addEventListener('keydown', (e) => {
      if (e.key === 'Tab') {
        if (e.shiftKey && document.activeElement === firstElement) {
          e.preventDefault();
          lastElement.focus();
        } else if (!e.shiftKey && document.activeElement === lastElement) {
          e.preventDefault();
          firstElement.focus();
        }
      }
    });
  }
}
```

## Performance Optimizations

### Virtual Scrolling for Large Lists
```javascript
function createVirtualList(container, items, itemHeight) {
  const viewportHeight = container.clientHeight;
  const visibleItems = Math.ceil(viewportHeight / itemHeight) + 1;
  
  let scrollTop = 0;
  
  function render() {
    const startIndex = Math.floor(scrollTop / itemHeight);
    const endIndex = Math.min(startIndex + visibleItems, items.length);
    
    const visibleItems = items.slice(startIndex, endIndex);
    container.innerHTML = visibleItems
      .map((item, index) => renderItem(item, startIndex + index))
      .join('');
  }
  
  container.addEventListener('scroll', () => {
    scrollTop = container.scrollTop;
    requestAnimationFrame(render);
  });
  
  return { render };
}
```

### Efficient DOM Updates
```javascript
// Batch DOM updates using DocumentFragment
function batchDOMUpdates(container, items, renderItem) {
  const fragment = document.createDocumentFragment();
  
  items.forEach(item => {
    const element = renderItem(item);
    fragment.appendChild(element);
  });
  
  container.appendChild(fragment);
}

// Use requestAnimationFrame for smooth animations
function animateElement(element, properties, duration) {
  const start = performance.now();
  const startValues = getComputedStyles(element, properties);
  
  function animate(currentTime) {
    const elapsed = currentTime - start;
    const progress = Math.min(elapsed / duration, 1);
    
    updateStyles(element, startValues, properties, progress);
    
    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  }
  
  requestAnimationFrame(animate);
}
```

## Best Practices

### Component Design
1. **Single Responsibility** - Each component should have one clear purpose
2. **Composability** - Build larger components from smaller, reusable pieces
3. **Data Flow** - Pass data down, events up
4. **Accessibility First** - Include ARIA labels and keyboard support from the start

### Performance
1. **Event Delegation** - Use delegation for dynamic content
2. **Debounce Inputs** - Prevent excessive function calls
3. **Virtual Lists** - Handle large datasets efficiently
4. **Batch Updates** - Group DOM changes together

### Maintainability
1. **Consistent Naming** - Use clear, descriptive names
2. **Modular CSS** - Organize styles by component
3. **Documentation** - Comment complex interactions
4. **Testing** - Write tests for user interactions

---

*See also: [Performance Optimization](Performance-Optimization.md), [Coding Guidelines](Coding-Guidelines.md)*
