# WriteBee Architecture Documentation

## System Overview

WriteBee is a Chrome extension built with Manifest V3 that provides on-device AI capabilities. The architecture is designed for privacy, performance, and extensibility.

```
┌─────────────────────────────────────────────────────────────┐
│                     Chrome Browser                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌───────────────────┐  │
│  │   Content   │  │   Service   │  │     Side Panel    │  │
│  │   Scripts   │  │   Worker    │  │    (HTML/JS/CSS)  │  │
│  └─────────────┘  └─────────────┘  └───────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Chrome AI APIs & Storage                │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Manifest Configuration (`manifest.json`)

**Key Sections:**

```json
{
  "manifest_version": 3,
  "permissions": [
    "activeTab",
    "storage",
    "contextMenus",
    "sidePanel",
    "offscreen",
    "scripting"
  ],
  "host_permissions": [
    "<all_urls>"
  ],
  "background": {
    "service_worker": "background.js"
  },
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content.js"],
      "css": ["styles.css"]
    }
  ],
  "side_panel": {
    "default_path": "side_panel.html"
  }
}
```

### 2. Service Worker (`background.js`)

**Responsibilities:**
- Extension lifecycle management
- Message routing between components
- Offscreen document management
- Background task coordination

**Key Functions:**

```javascript
// Lifecycle management
chrome.runtime.onInstalled.addListener(handleInstall);
chrome.runtime.onStartup.addListener(handleStartup);

// Message handling
chrome.runtime.onMessage.addListener(routeMessages);

// Offscreen document management
async function createOffscreenDocument() {
  // Create hidden document for background tasks
}

// Background processing
async function processBackgroundTask(task) {
  // Long-running AI operations
}
```

### 3. Content Script (`content.js`)

**Responsibilities:**
- Page content injection
- Text selection detection
- Platform integration
- UI element management

**Architecture:**

```javascript
// Main content script flow
class ContentScriptManager {
  constructor() {
    this.modules = new Map();
    this.state = {
      active: false,
      platform: null,
      selection: null
    };
  }

  async initialize() {
    // Detect platform
    this.detectPlatform();
    
    // Initialize modules
    await this.loadModules();
    
    // Setup event listeners
    this.setupEventListeners();
    
    // Inject UI
    this.injectUIElements();
  }

  detectPlatform() {
    // Check URL for platform detection
    // Load platform-specific module
  }

  async loadModules() {
    // Dynamic module loading based on context
  }
}
```

### 4. Side Panel (`side_panel.js`)

**Responsibilities:**
- Chat interface management
- File upload handling
- Prompt library display
- Conversation history

**Component Structure:**

```javascript
// Side panel component architecture
class SidePanelManager {
  constructor() {
    this.components = {
      chat: new ChatComponent(),
      prompts: new PromptLibrary(),
      upload: new FileUpload(),
      history: new ConversationHistory()
    };
  }

  async initialize() {
    // Load components
    await this.loadComponents();
    
    // Setup communication
    this.setupMessageHandlers();
    
    // Restore state
    await this.restoreState();
  }
}
```

## Module System

### Module Architecture

```
modules/
├── ai/                    # AI processing
│   ├── aiService.js      # Core AI service
│   ├── grammarChecker.js # Grammar checking
│   └── multimodal.js     # Image/audio processing
├── platforms/            # Platform integrations
│   ├── gmail.js
│   ├── outlook.js
│   ├── linkedin.js
│   └── ...
├── rag/                  # RAG engine
│   ├── ragEngine.js     # Main RAG logic
│   ├── vectorizer.js    # Text vectorization
│   └── chunker.js       # Text chunking
├── ui/                   # UI components
│   ├── toolbar.js       # Floating toolbar
│   ├── dialog.js        # Modal dialogs
│   └── buttons.js       # Action buttons
└── utils/               # Utilities
    ├── storage.js       # Storage wrapper
    ├── messaging.js     # Message passing
    └── logger.js        # Logging system
```

### Module Loading System

```javascript
// Dynamic module loader
class ModuleLoader {
  constructor() {
    this.modules = new Map();
    this.dependencies = new Map();
  }

  async loadModule(moduleName, dependencies = []) {
    if (this.modules.has(moduleName)) {
      return this.modules.get(moduleName);
    }

    // Load dependencies first
    for (const dep of dependencies) {
      await this.loadModule(dep);
    }

    // Load module
    const module = await import(`./modules/${moduleName}.js`);
    this.modules.set(moduleName, module);
    
    return module;
  }

  async initializeModules(context) {
    // Load modules based on context
    const requiredModules = this.getRequiredModules(context);
    
    for (const module of requiredModules) {
      await this.loadModule(module.name, module.deps);
    }
  }
}
```

## Data Flow

### 1. Text Processing Flow

```
User selects text
    ↓
Content script detects selection
    ↓
Floating toolbar appears
    ↓
User clicks action
    ↓
Action sent to AI service
    ↓
AI processes text locally
    ↓
Result displayed in side panel
    ↓
User can copy/use result
```

### 2. Chat Flow

```
User types message
    ↓
Message sent to background
    ↓
Context retrieved (if RAG)
    ↓
AI generates response
    ↓
Response streamed to side panel
    ↓
Message added to history
```

### 3. File Processing Flow

```
User uploads file
    ↓
File validated and processed
    ↓
Content extracted (text, images, etc.)
    ↓
For PDFs: RAG indexing
    ↓
Content available for chat/actions
    ↓
Results displayed to user
```

## Communication Patterns

### 1. Message Passing

```javascript
// Message types
const MESSAGE_TYPES = {
  TEXT_PROCESS: 'text_process',
  CHAT_MESSAGE: 'chat_message',
  FILE_UPLOAD: 'file_upload',
  PLATFORM_ACTION: 'platform_action',
  STATE_UPDATE: 'state_update'
};

// Message structure
class Message {
  constructor(type, data, metadata = {}) {
    this.type = type;
    this.data = data;
    this.metadata = {
      timestamp: Date.now(),
      source: 'content_script',
      ...metadata
    };
  }
}

// Message handler
class MessageHandler {
  constructor() {
    this.handlers = new Map();
  }

  registerHandler(type, handler) {
    this.handlers.set(type, handler);
  }

  async handleMessage(message) {
    const handler = this.handlers.get(message.type);
    if (handler) {
      return await handler(message);
    }
    throw new Error(`No handler for message type: ${message.type}`);
  }
}
```

### 2. Event System

```javascript
// Event emitter
class EventEmitter {
  constructor() {
    this.events = new Map();
  }

  on(event, listener) {
    if (!this.events.has(event)) {
      this.events.set(event, new Set());
    }
    this.events.get(event).add(listener);
  }

  emit(event, data) {
    if (this.events.has(event)) {
      for (const listener of this.events.get(event)) {
        listener(data);
      }
    }
  }

  off(event, listener) {
    if (this.events.has(event)) {
      this.events.get(event).delete(listener);
    }
  }
}

// Global event bus
const eventBus = new EventEmitter();

// Usage
eventBus.on('text_selected', (text) => {
  // Handle text selection
});

eventBus.emit('text_selected', selectedText);
```

## Storage Architecture

### 1. Storage Layers

```
┌─────────────────────────────────┐
│         Application Layer       │
│  (State management, caching)    │
├─────────────────────────────────┤
│         Storage API Layer       │
│   (chrome.storage wrappers)     │
├─────────────────────────────────┤
│         Chrome Storage          │
│   (local, sync, session)        │
└─────────────────────────────────┘
```

### 2. Storage Implementation

```javascript
// Storage manager
class StorageManager {
  constructor() {
    this.storage = chrome.storage.local;
    this.cache = new Map();
    this.listeners = new Map();
  }

  async set(key, value) {
    // Update cache
    this.cache.set(key, value);
    
    // Persist to storage
    await this.storage.set({ [key]: value });
    
    // Notify listeners
    this.notifyListeners(key, value);
  }

  async get(key, defaultValue = null) {
    // Check cache first
    if (this.cache.has(key)) {
      return this.cache.get(key);
    }
    
    // Load from storage
    const result = await this.storage.get(key);
    const value = result[key] || defaultValue;
    
    // Update cache
    this.cache.set(key, value);
    
    return value;
  }

  async delete(key) {
    this.cache.delete(key);
    await this.storage.remove(key);
    this.notifyListeners(key, null);
  }

  addListener(key, listener) {
    if (!this.listeners.has(key)) {
      this.listeners.set(key, new Set());
    }
    this.listeners.get(key).add(listener);
  }

  notifyListeners(key, value) {
    if (this.listeners.has(key)) {
      for (const listener of this.listeners.get(key)) {
        listener(value);
      }
    }
  }
}
```

### 3. Data Schema

```javascript
// Storage schema
const STORAGE_SCHEMA = {
  // User preferences
  preferences: {
    language: 'en',
    outputFormat: 'markdown',
    defaultLength: 'medium',
    defaultTone: 'professional'
  },

  // Chat history
  conversations: [
    {
      id: 'uuid',
      title: 'Conversation title',
      messages: [],
      timestamp: 1234567890,
      platform: 'general'
    }
  ],

  // Prompt library
  prompts: [
    {
      id: 'uuid',
      name: 'Prompt name',
      category: 'text',
      template: 'Prompt template {variable}',
      variables: ['variable'],
      usageCount: 0,
      createdAt: 1234567890
    }
  ],

  // Platform settings
  platformSettings: {
    gmail: { enabled: true, templates: [] },
    linkedin: { enabled: true, tone: 'professional' },
    // ... other platforms
  },

  // AI model state
  aiState: {
    modelDownloaded: false,
    modelVersion: '1.0',
    lastUsed: 1234567890,
    performanceStats: {}
  }
};
```

## AI Integration Architecture

### 1. AI Service Layer

```javascript
// AI service abstraction
class AIService {
  constructor() {
    this.sessions = new Map();
    this.cache = new LRUCache(100); // Cache 100 responses
  }

  async initialize() {
    // Check AI API availability
    if (!chrome.ai) {
      throw new Error('Chrome AI API not available');
    }

    // Initialize model
    await this.initializeModel();
  }

  async processText(action, text, options = {}) {
    // Check cache
    const cacheKey = this.getCacheKey(action, text, options);
    if (this.cache.has(cacheKey)) {
      return this.cache.get(cacheKey);
    }

    // Process with AI
    const result = await this.callAI(action, text, options);
    
    // Cache result
    this.cache.set(cacheKey, result);
    
    return result;
  }

  async callAI(action, text, options) {
    const prompt = this.buildPrompt(action, text, options);
    
    try {
      const session = await chrome.ai.createTextSession();
      const result = await session.prompt(prompt, {
        temperature: options.temperature || 0.7,
        maxTokens: options.maxTokens || 1000
      });
      
      return this.parseResult(result, action);
    } catch (error) {
      throw new AIError(`AI processing failed: ${error.message}`, {
        action,
        textLength: text.length,
        options
      });
    }
  }
}
```

### 2. RAG Engine Architecture

```javascript
// RAG engine implementation
class RAGEngine {
  constructor() {
    this.index = new InvertedIndex();
    this.vectorizer = new TFIDFVectorizer();
    this.chunker = new TextChunker();
  }

  async indexDocument(document) {
    // Chunk document
    const chunks = this.chunker.chunk(document.text);
    
    // Process each chunk
    for (const chunk of chunks) {
      // Vectorize chunk
      const vector = await this.vectorizer.vectorize(chunk.text);
      
      // Add to index
      this.index.add(chunk, vector, document.metadata);
    }
  }

  async search(query, options = {}) {
    // Vectorize query
    const queryVector = await this.vectorizer.vectorize(query);
    
    // Search index
    const results = this.index.search(queryVector, options);
    
    // Score and rank results
    const scoredResults = this.scoreResults(results, query);
    
    // Return top results
    return scoredResults.slice(0, options.limit || 5);
  }

  scoreResults(results, query) {
    return results.map(result => {
      // Calculate semantic similarity
      const semanticScore = cosineSimilarity(result.vector, queryVector);
      
      // Calculate keyword match score
      const keywordScore = this.calculateKeywordScore(result.text, query);
      
      // Combined score (weighted)
      const totalScore = (semanticScore * 0.6) + (keywordScore * 0.4);
      
      return {
        ...result,
        scores: { semantic: semanticScore, keyword: keywordScore },
        totalScore
      };
    }).sort((a, b) => b.totalScore - a.totalScore);
  }
}
```

## UI Architecture

### 1. Component System

```javascript
// Base component
class UIComponent {
  constructor(config) {
    this.id = config.id;
    this.element = null;
    this.state = config.initialState || {};
    this.eventHandlers = new Map();
  }

  render() {
    // Create DOM element
    this.element = this.createElement();
    
    // Apply styles
    this.applyStyles();
    
    // Setup event listeners
    this.setupEventListeners();
    
    return this.element;
  }

  updateState(newState) {
    this.state = { ...this.state, ...newState };
    this.onStateChange();
  }

  onStateChange() {
    // Update UI based on state changes
  }

  destroy() {
    // Cleanup event listeners
    this.cleanupEventListeners();
    
    // Remove element from DOM
    if (this.element && this.element.parentNode) {
      this.element.parentNode.removeChild(this.element);
    }
  }
}

// Floating toolbar component
class FloatingToolbar extends UIComponent {
  constructor() {
    super({
      id: 'writebee-toolbar',
      initialState: {
        visible: false,
        position: { x: 0, y: 0 },
        actions: []
      }
    });
  }

  createElement() {
    const toolbar = document.createElement('div');
    toolbar.className = 'writebee-floating-toolbar';
    toolbar.style.cssText = `
      position: absolute;
      display: none;
      z-index: 10000;
    `;
    
    // Add action buttons
    this.state.actions.forEach(action => {
      const button = this.createActionButton(action);
      toolbar.appendChild(button);
    });
    
    return toolbar;
  }

  showAt(position) {
    this.updateState({ visible: true, position });
    this.element.style.display = 'flex';
    this.element.style.left = `${position.x}px`;
    this.element.style.top = `${position.y}px`;
  }

  hide() {
    this.updateState({ visible: false });
    this.element.style.display = 'none';
  }
}
```

### 2. CSS Architecture

```css
/* Design tokens */
:root {
  /* Colors */
  --writebee-primary: #FFD700;
  --writebee-secondary: #FFA500;
  --writebee-accent: #FF6B00;
  --writebee-background: #FFF8E1;
  --writebee-surface: #FFFFFF;
  --writebee-text: #333333;
  --writebee-text-secondary: #666666;
  
  /* Typography */
  --writebee-font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --writebee-font-size-base: 14px;
  --writebee-line-height: 1.5;
  
  /* Spacing */
  --writebee-spacing-xs: 4px;
  --writebee-spacing-sm: 8px;
  --writebee-spacing-md: 16px;
  --writebee-spacing-lg: 24px;
  --writebee-spacing-xl: 32px;
  
  /* Borders */
  --writebee-border-radius: 8px;
  --writebee-border-width: 1px;
  --writebee-border-color: rgba(0, 0, 0, 0.1);
  
  /* Shadows */
  --writebee-shadow-sm: 0 2px 4px rgba(0, 0, 0, 0.1);
  --writebee-shadow-md: 0 4px 8px rgba(0, 0, 0, 0.1);
  --writebee-shadow-lg: 0 8px 16px rgba(0, 0, 0, 0.1);
  
  /* Transitions */
  --writebee-transition-fast: 150ms ease;
  --writebee-transition-normal: 250ms ease;
  --writebee-transition-slow: 350ms ease;
}

/* Component styles */
.writebee-component {
  /* Base component styles */
}

.writebee-floating-toolbar {
  /* Floating toolbar specific styles */
}

.writebee-side-panel {
  /* Side panel specific styles */
}

/* Utility classes */
.writebee-hidden {
  display: none !important;
}

.writebee-visible {
  display: block !important;
}

.writebee-loading {
  opacity: 0.6;
  pointer-events: none;
}
```

## Performance Optimization

### 1. Lazy Loading

```javascript
// Module lazy loading
class LazyLoader {
  constructor() {
    this.loadedModules = new Set();
    this.loadingPromises = new Map();
  }

  async loadModule(moduleName) {
    // If already loaded, return immediately
    if (this.loadedModules.has(moduleName)) {
      return;
    }

    // If currently loading, return the promise
    if (this.loadingPromises.has(moduleName)) {
      return this.loadingPromises.get(moduleName);
    }

    // Start loading
    const loadPromise = this.loadModuleInternal(moduleName);
    this.loadingPromises.set(moduleName, loadPromise);

    try {
      await loadPromise;
      this.loadedModules.add(moduleName);
    } finally {
      this.loadingPromises.delete(moduleName);
    }
  }

  async loadModuleInternal(moduleName) {
    // Dynamic import
    return import(`./modules/${moduleName}.js`);
  }
}
```

### 2. Caching Strategy

```javascript
// Multi-level cache
class CacheManager {
  constructor() {
    this.memoryCache = new LRUCache(100); // 100 items in memory
    this.storageCache = new StorageCache(); // Persistent storage
  }

  async get(key) {
    // Check memory cache first
    if (this.memoryCache.has(key)) {
      return this.memoryCache.get(key);
    }

    // Check storage cache
    const storageValue = await this.storageCache.get(key);
    if (storageValue !== null) {
      // Update memory cache
      this.memoryCache.set(key, storageValue);
      return storageValue;
    }

    return null;
  }

  async set(key, value, options = {}) {
    // Update memory cache
    this.memoryCache.set(key, value);
    
    // Update storage cache if persistent
    if (options.persistent) {
      await this.storageCache.set(key, value, options.ttl);
    }
  }
}
```

### 3. Resource Management

```javascript
// Resource manager
class ResourceManager {
  constructor() {
    this.resources = new Map();
    this.memoryLimit = 50 * 1024 * 1024; // 50MB
    this.currentMemory = 0;
  }

  registerResource(id, resource, size) {
    this.resources.set(id, { resource, size });
    this.currentMemory += size;
    
    // Cleanup if over limit
    if (this.currentMemory > this.memoryLimit) {
      this.cleanupOldResources();
    }
  }

  cleanupOldResources() {
    // Remove oldest resources until under limit
    const entries = Array.from(this.resources.entries());
    
    // Sort by last access time (if available)
    entries.sort((a, b) => a[1].lastAccess - b[1].lastAccess);
    
    for (const [id, data] of entries) {
      if (this.currentMemory <= this.memoryLimit * 0.8) {
        break;
      }
      
      this.resources.delete(id);
      this.currentMemory -= data.size;
      
      // Cleanup resource if it has cleanup method
      if (data.resource.cleanup) {
        data.resource.cleanup();
      }
    }
  }
}
```

## Security Architecture

### 1. Input Validation

```javascript
// Input sanitizer
class InputSanitizer {
  static sanitizeText(text) {
    if (typeof text !== 'string') {
      throw new Error('Input must be a string');
    }

    // Remove script tags
    text = text.replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '');
    
    // Remove other dangerous tags
    text = text.replace(/<(\/)?(iframe|object|embed|link|meta|style)[^>]*>/gi, '');
    
    // Escape HTML entities
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
  }

  static validateUrl(url) {
    try {
      const parsed = new URL(url);
      
      // Allow only http/https
      if (!['http:', 'https:'].includes(parsed.protocol)) {
        return false;
      }
      
      // Additional validation
      return true;
    } catch {
      return false;
    }
  }

  static validateFile(file, allowedTypes) {
    // Check file type
    if (!allowedTypes.includes(file.type)) {
      throw new Error(`File type ${file.type} not allowed`);
    }

    // Check file size (max 10MB)
    if (file.size > 10 * 1024 * 1024) {
      throw new Error('File too large (max 10MB)');
    }

    return true;
  }
}
```

### 2. Permission Management

```javascript
// Permission manager
class PermissionManager {
  constructor() {
    this.grantedPermissions = new Set();
    this.requestedPermissions = new Set();
  }

  async requestPermission(permission) {
    // Check if already granted
    if (this.grantedPermissions.has(permission)) {
      return true;
    }

    // Request permission
    try {
      const granted = await chrome.permissions.request({
        permissions: [permission]
      });

      if (granted) {
        this.grantedPermissions.add(permission);
        return true;
      }
    } catch (error) {
      console.error('Permission request failed:', error);
    }

    return false;
  }

  async checkPermission(permission) {
    try {
      const result = await chrome.permissions.contains({
        permissions: [permission]
      });
      return result;
    } catch (error) {
      return false;
    }
  }

  async revokePermission(permission) {
    try {
      await chrome.permissions.remove({
        permissions: [permission]
      });
      this.grantedPermissions.delete(permission);
      return true;
    } catch (error) {
      return false;
    }
  }
}
```

## Testing Architecture

### 1. Test Structure

```
tests/
├── unit/                 # Unit tests
│   ├── ai/
│   ├── rag/
│   ├── platforms/
│   └── utils/
├── integration/          # Integration tests
│   ├── content-script/
│   ├── side-panel/
│   └── background/
├── e2e/                 # End-to-end tests
│   ├── gmail/
│   ├── linkedin/
│   └── general/
└── fixtures/            # Test data
    ├── pdfs/
    ├── images/
    └── text/
```

### 2. Mock System

```javascript
// Mock Chrome API for testing
class MockChromeAPI {
  constructor() {
    this.storage = {
      local: {
        data: new Map(),
        async set(items) {
          Object.entries(items).forEach(([key, value]) => {
            this.data.set(key, value);
          });
        },
        async get(keys) {
          const result = {};
          keys.forEach(key => {
            result[key] = this.data.get(key) || null;
          });
          return result;
        }
      }
    };

    this.ai = {
      async createTextSession() {
        return {
          async prompt(text, options) {
            // Mock AI response
            return `Mock response to: ${text}`;
          }
        };
      }
    };
  }
}

// Use in tests
global.chrome = new MockChromeAPI();
```

## Deployment Architecture

### 1. Build Process

```bash
# Build script
#!/bin/bash

# Clean build directory
rm -rf build/
mkdir -p build/

# Copy source files
cp -r *.js *.html *.css manifest.json build/
cp -r modules/ build/
cp -r libs/ build/
cp -r icons/ build/

# Minify JavaScript (optional)
# uglifyjs build/*.js -o build/*.min.js

# Create ZIP for Chrome Web Store
zip -r writebee.zip build/ -x "*.git*" "*.DS_Store"

echo "Build complete: writebee.zip"
```

### 2. Version Management

```javascript
// Version checker
class VersionManager {
  constructor() {
    this.currentVersion = chrome.runtime.getManifest().version;
    this.lastVersion = null;
  }

  async checkForUpdates() {
    // Get stored version
    const storage = await chrome.storage.local.get(['lastVersion']);
    this.lastVersion = storage.lastVersion;

    // Check if new version
    if (this.lastVersion !== this.currentVersion) {
      await this.handleVersionUpdate();
    }
  }

  async handleVersionUpdate() {
    // Migration logic based on version
    const migrations = this.getMigrations();
    
    for (const migration of migrations) {
      if (this.shouldRunMigration(migration)) {
        await migration.execute();
      }
    }

    // Update stored version
    await chrome.storage.local.set({ lastVersion: this.currentVersion });
  }

  getMigrations() {
    return [
      {
        from: '1.0',
        to: '1.1',
        execute: async () => {
          // Migrate data from v1.0 to v1.1
        }
      },
      {
        from: '1.1',
        to: '1.2',
        execute: async () => {
          // Migrate data from v1.1 to v1.2
        }
      }
    ];
  }
}
```

## Monitoring & Analytics

### 1. Performance Monitoring

```javascript
// Performance tracker
class PerformanceTracker {
  constructor() {
    this.metrics = new Map();
    this.startTimes = new Map();
  }

  startMeasurement(name) {
    this.startTimes.set(name, performance.now());
  }

  endMeasurement(name) {
    const startTime = this.startTimes.get(name);
    if (startTime) {
      const duration = performance.now() - startTime;
      this.recordMetric(name, duration);
      this.startTimes.delete(name);
    }
  }

  recordMetric(name, value) {
    if (!this.metrics.has(name)) {
      this.metrics.set(name, []);
    }
    this.metrics.get(name).push(value);
  }

  getMetrics() {
    const result = {};
    for (const [name, values] of this.metrics) {
      result[name] = {
        count: values.length,
        avg: values.reduce((a, b) => a + b, 0) / values.length,
        min: Math.min(...values),
        max: Math.max(...values),
        p95: this.percentile(values, 95)
      };
    }
    return result;
  }

  percentile(values, p) {
    const sorted = [...values].sort((a, b) => a - b);
    const index = Math.ceil((p / 100) * sorted.length) - 1;
    return sorted[index];
  }
}
```

### 2. Error Tracking

```javascript
// Error handler
class ErrorHandler {
  constructor() {
    this.errors = [];
    this.maxErrors = 100;
  }

  captureError(error, context = {}) {
    const errorRecord = {
      timestamp: Date.now(),
      error: {
        message: error.message,
        stack: error.stack,
        name: error.name
      },
      context,
      userAgent: navigator.userAgent,
      extensionVersion: chrome.runtime.getManifest().version
    };

    this.errors.push(errorRecord);

    // Keep only recent errors
    if (this.errors.length > this.maxErrors) {
      this.errors = this.errors.slice(-this.maxErrors);
    }

    // Log to console in development
    if (process.env.NODE_ENV === 'development') {
      console.error('WriteBee Error:', errorRecord);
    }

    return errorRecord;
  }

  getErrors() {
    return [...this.errors];
  }

  clearErrors() {
    this.errors = [];
  }
}
```

This architecture document provides a comprehensive overview of WriteBee's system design, covering all major components, data flows, and implementation details.