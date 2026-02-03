# WriteBee Developer Guide

## Getting Started

### Prerequisites

- **Chrome 138+** (Canary/Dev recommended)
- **Git** for version control
- **Basic knowledge** of JavaScript, HTML, CSS
- **Chrome Extension Manifest V3** understanding

### Development Environment Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/writebee.git
   cd writebee
   ```

2. **Enable Chrome Developer Features**
   - Open Chrome and navigate to `chrome://flags`
   - Enable:
     - `#optimization-guide-on-device-model` → **Enabled BypassPerfRequirement**
     - `#prompt-api-for-gemini-nano` → **Enabled**
   - Restart Chrome

3. **Load Extension in Developer Mode**
   - Open `chrome://extensions/`
   - Enable **Developer mode** (top right toggle)
   - Click **Load unpacked**
   - Select the WriteBee folder

## Project Structure

```
WriteBee/
├── manifest.json          # Extension configuration
├── background.js         # Service worker (background)
├── content.js           # Main content script
├── side_panel.html      # Side panel interface
├── side_panel.js        # Side panel logic
├── styles.css          # Global styles
├── modules/            # Feature modules
│   ├── ai.js           # Core AI functions
│   ├── aiService.js    # AI service wrapper
│   ├── ragEngine.js    # RAG implementation
│   ├── gmail.js        # Gmail integration
│   ├── outlook.js      # Outlook integration
│   ├── linkedin.js     # LinkedIn integration
│   ├── twitter.js      # Twitter integration
│   ├── github.js       # GitHub integration
│   ├── youtube.js      # YouTube integration
│   ├── multimodal.js   # Image/audio processing
│   ├── grammarChecker.js # Grammar checking
│   ├── promptLibrary.js # Prompt management
│   └── ...             # Other modules
├── libs/               # External libraries
├── icons/              # Extension icons
├── imagenes/           # Images and screenshots
└── docs/              # Documentation
```

## Module Architecture

### 1. Content Script (`content.js`)

The main entry point injected into web pages.

**Responsibilities:**
- Detect text selection
- Inject floating toolbar
- Handle platform-specific integrations
- Communicate with background script

**Key Functions:**
```javascript
// Initialize content script
initializeContentScript()

// Handle text selection
handleTextSelection(event)

// Inject platform-specific features
injectPlatformFeatures()

// Communicate with side panel
sendToSidePanel(message)
```

### 2. Background Service Worker (`background.js`)

Manages extension lifecycle and background tasks.

**Responsibilities:**
- Handle extension installation/updates
- Manage offline storage
- Coordinate between components
- Handle long-running tasks

**Key Functions:**
```javascript
// Extension lifecycle
chrome.runtime.onInstalled.addListener()

// Message routing
chrome.runtime.onMessage.addListener()

// Offscreen document management
createOffscreenDocument()
```

### 3. Side Panel (`side_panel.js`)

Main user interface for chat and AI features.

**Responsibilities:**
- Chat interface management
- Prompt library display
- File upload handling
- Conversation history

**Key Functions:**
```javascript
// Initialize side panel
initializeSidePanel()

// Handle chat messages
handleChatMessage(message)

// Manage prompt library
loadPromptLibrary()

// Handle file uploads
handleFileUpload(file)
```

## Adding New Features

### Step 1: Create Module

Create a new file in `modules/` directory:

```javascript
// modules/newFeature.js
export class NewFeature {
  constructor() {
    // Initialization
  }

  async initialize() {
    // Setup code
  }

  async process(data) {
    // Feature logic
  }

  cleanup() {
    // Cleanup resources
  }
}
```

### Step 2: Register Module

Add module to content script initialization:

```javascript
// In content.js
import { NewFeature } from './modules/newFeature.js';

// Initialize when needed
const newFeature = new NewFeature();
await newFeature.initialize();
```

### Step 3: Add UI Integration

#### For Floating Toolbar:
```javascript
// In toolbarConfig.js
const toolbarActions = [
  // ... existing actions
  {
    id: 'new-feature',
    label: 'New Feature',
    icon: 'icon-path',
    action: async (text) => {
      const result = await newFeature.process(text);
      return result;
    }
  }
];
```

#### For Side Panel:
```javascript
// In side_panel.js
function addNewFeatureUI() {
  // Add UI elements
  // Handle interactions
}
```

### Step 4: Update Manifest

If new permissions are needed:

```json
{
  "permissions": [
    // ... existing permissions
    "newPermission"
  ]
}
```

## Platform Integration Guide

### Template for Platform Module

```javascript
// modules/platformTemplate.js
export class PlatformIntegration {
  constructor() {
    this.platformName = 'PlatformName';
    this.selectors = {
      composeButton: '.compose-selector',
      textArea: '.textarea-selector',
      // ... other selectors
    };
  }

  // Check if on platform
  isOnPlatform() {
    return window.location.hostname.includes('platform.com');
  }

  // Initialize integration
  async initialize() {
    if (!this.isOnPlatform()) return;

    this.injectUI();
    this.setupEventListeners();
  }

  // Inject UI elements
  injectUI() {
    // Create and inject buttons/UI
  }

  // Handle platform-specific actions
  async handleAction(action, data) {
    switch (action) {
      case 'generate':
        return await this.generateContent(data);
      case 'summarize':
        return await this.summarizeContent(data);
      // ... other actions
    }
  }

  // Cleanup
  cleanup() {
    // Remove injected elements
    // Clear event listeners
  }
}
```

## AI Integration

### Using Chrome AI API

```javascript
// Basic AI call
async function callAI(prompt, options = {}) {
  try {
    const session = await chrome.ai.createTextSession();
    const result = await session.prompt(prompt, options);
    return result;
  } catch (error) {
    console.error('AI call failed:', error);
    throw error;
  }
}

// With streaming
async function streamAI(prompt, onChunk) {
  const session = await chrome.ai.createTextSession();
  const stream = await session.promptStreaming(prompt);
  
  for await (const chunk of stream) {
    onChunk(chunk);
  }
}
```

### Custom Prompt Templates

```javascript
// Create reusable prompts
const promptTemplates = {
  summarize: `Please summarize the following text in {length} format:
  
  {text}
  
  Focus on the main points and key takeaways.`,
  
  translate: `Translate the following text from {sourceLang} to {targetLang}:
  
  {text}
  
  Maintain the original tone and formatting.`,
  
  // ... more templates
};
```

## RAG Engine Development

### Adding New Document Types

```javascript
// Extend RAG engine for new document type
class CustomDocumentProcessor {
  async process(document) {
    // Extract text
    const text = await this.extractText(document);
    
    // Chunk text
    const chunks = this.chunkText(text);
    
    // Create embeddings
    const vectors = await this.createEmbeddings(chunks);
    
    return { text, chunks, vectors };
  }

  chunkText(text, chunkSize = 300, overlap = 50) {
    // Custom chunking logic
  }
}
```

### Custom Scoring Algorithms

```javascript
// Implement custom scoring
function customScore(query, chunk, options = {}) {
  const semanticScore = cosineSimilarity(query.vector, chunk.vector);
  const keywordScore = keywordMatchScore(query.text, chunk.text);
  
  // Weighted combination
  return (semanticScore * options.semanticWeight || 0.6) +
         (keywordScore * options.keywordWeight || 0.4);
}
```

## UI Development

### Component Structure

```html
<!-- Example component -->
<div class="writebee-component" data-feature="feature-name">
  <div class="component-header">
    <h3>Component Title</h3>
    <button class="close-button">×</button>
  </div>
  <div class="component-body">
    <!-- Content -->
  </div>
  <div class="component-footer">
    <!-- Actions -->
  </div>
</div>
```

### Styling Guidelines

```css
/* Use WriteBee design system */
.writebee-component {
  /* Design tokens */
  --writebee-primary: #FFD700;
  --writebee-secondary: #FFA500;
  --writebee-background: #FFF8E1;
  --writebee-text: #333333;
  
  /* Component styles */
  background: var(--writebee-background);
  border: 1px solid var(--writebee-primary);
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

/* Responsive design */
@media (max-width: 768px) {
  .writebee-component {
    /* Mobile styles */
  }
}
```

## Testing

### Unit Tests

```javascript
// Example test using Jest-like syntax
describe('AI Service', () => {
  beforeEach(() => {
    // Setup
  });

  test('summarizeText returns correct format', async () => {
    const text = 'Long text to summarize...';
    const result = await aiService.summarizeText(text);
    
    expect(result).toHaveProperty('summary');
    expect(result.summary.length).toBeLessThan(text.length);
  });

  test('translateText handles different languages', async () => {
    const translations = await Promise.all([
      aiService.translateText('Hello', 'es'),
      aiService.translateText('Hello', 'fr'),
      aiService.translateText('Hello', 'de')
    ]);
    
    expect(translations).toHaveLength(3);
  });
});
```

### Integration Tests

```javascript
// Test platform integration
describe('Gmail Integration', () => {
  test('injects AI button in compose window', () => {
    // Mock Gmail environment
    document.body.innerHTML = '<div class="gmail-compose"></div>';
    
    gmailIntegration.initialize();
    
    const aiButton = document.querySelector('.writebee-gmail-button');
    expect(aiButton).not.toBeNull();
  });
});
```

## Debugging

### Chrome DevTools

1. **Content Script Debugging:**
   - Open DevTools on any page
   - Go to Sources → Content scripts
   - Set breakpoints in WriteBee files

2. **Background Script Debugging:**
   - Go to `chrome://extensions/`
   - Click "service worker" link for WriteBee
   - Opens DevTools for background script

3. **Side Panel Debugging:**
   - Open side panel
   - Right-click → Inspect

### Logging

```javascript
// Use structured logging
const logger = {
  info: (message, data) => console.log(`[WriteBee INFO] ${message}`, data),
  warn: (message, data) => console.warn(`[WriteBee WARN] ${message}`, data),
  error: (message, error) => console.error(`[WriteBee ERROR] ${message}`, error),
  debug: (message, data) => console.debug(`[WriteBee DEBUG] ${message}`, data)
};

// Usage
logger.info('Module initialized', { module: 'gmail', time: Date.now() });
```

## Performance Optimization

### Memory Management

```javascript
// Clean up large objects
function processLargeDocument(document) {
  // Process in chunks
  const chunks = splitDocument(document);
  
  for (const chunk of chunks) {
    const result = await processChunk(chunk);
    // Clear chunk from memory
    chunk = null;
  }
  
  // Force garbage collection (where available)
  if (window.gc) window.gc();
}
```

### Lazy Loading

```javascript
// Load modules only when needed
async function loadModule(moduleName) {
  if (!loadedModules[moduleName]) {
    loadedModules[moduleName] = await import(`./modules/${moduleName}.js`);
  }
  return loadedModules[moduleName];
}
```

## Security Best Practices

### Input Validation

```javascript
function sanitizeInput(input) {
  // Remove script tags
  input = input.replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '');
  
  // Escape HTML entities
  const div = document.createElement('div');
  div.textContent = input;
  return div.innerHTML;
}
```

### Permission Management

```javascript
// Request permissions only when needed
async function requestPermission(permission) {
  try {
    const granted = await chrome.permissions.request({
      permissions: [permission]
    });
    
    if (!granted) {
      throw new Error(`Permission ${permission} not granted`);
    }
    
    return true;
  } catch (error) {
    logger.error('Permission request failed', error);
    return false;
  }
}
```

## Deployment

### Version Bumping

1. Update `manifest.json` version
2. Update changelog in `readme.md`
3. Create git tag
4. Build and test

### Chrome Web Store

1. **Package Extension:**
   ```bash
   zip -r writebee.zip . -x "*.git*" "node_modules/*" "*.DS_Store"
   ```

2. **Upload to Developer Dashboard:**
   - Go to Chrome Web Store Developer Dashboard
   - Upload new package
   - Update description and screenshots
   - Submit for review

## Contributing Workflow

1. **Fork Repository**
2. **Create Feature Branch**
   ```bash
   git checkout -b feature/new-feature
   ```
3. **Make Changes**
4. **Write Tests**
5. **Update Documentation**
6. **Submit Pull Request**

## Code Style

### JavaScript
- Use ES6+ features
- Async/await for promises
- Descriptive variable names
- JSDoc comments for public APIs

### HTML/CSS
- Semantic HTML
- BEM naming convention for CSS
- Responsive design principles
- Accessibility (ARIA labels)

## Troubleshooting

### Common Issues

1. **AI Model Not Loading:**
   - Check Chrome version (138+ required)
   - Verify AI flags are enabled
   - Check `chrome://on-device-internals`

2. **Extension Not Injecting:**
   - Check manifest permissions
   - Verify content script matches
   - Check console for errors

3. **Memory Issues:**
   - Reduce chunk sizes
   - Implement lazy loading
   - Clear unused data

### Getting Help

- Check existing issues on GitHub
- Review API documentation
- Test with minimal configuration
- Use Chrome DevTools for debugging

## Resources

- [Chrome Extension Documentation](https://developer.chrome.com/docs/extensions/)
- [Chrome AI API Reference](https://developer.chrome.com/docs/ai/)
- [Manifest V3 Migration Guide](https://developer.chrome.com/docs/extensions/migrating/to-manifest-v3/)
- [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)