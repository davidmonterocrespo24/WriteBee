# API Reference

This document provides comprehensive API documentation for WriteBee's public interfaces, Chrome API usage, and internal APIs.

## 🌐 Chrome Extension APIs

### chrome.ai API

WriteBee uses Chrome's built-in AI APIs for on-device processing.

#### LanguageModel API

```javascript
// Check AI availability
const available = await chrome.ai.languageModel.available();

// Create language model instance
const model = await chrome.ai.languageModel.create({
  systemPrompt: 'You are a helpful AI assistant.',
  temperature: 0.7,
  topK: 40,
  topP: 0.95
});

// Generate text
const result = await model.prompt('Summarize this text: ...');

// Streaming response
const stream = await model.promptStreaming('Translate to Spanish: ...');
for await (const chunk of stream) {
  console.log(chunk);
}
```

#### Available Models

```javascript
const models = {
  'gemini-nano': {
    capabilities: ['text-generation', 'summarization', 'translation'],
    maxTokens: 4096,
    languages: ['en', 'es', 'fr', 'de', 'it', 'pt', 'ja', 'zh', 'ko']
  }
};
```

#### Error Handling

```javascript
try {
  const result = await chrome.ai.languageModel.create(options);
} catch (error) {
  switch (error.message) {
    case 'Model not available':
      // Handle missing model
      break;
    case 'Insufficient resources':
      // Handle resource constraints
      break;
    case 'Permission denied':
      // Handle permission issues
      break;
    default:
      // Handle other errors
  }
}
```

### chrome.storage API

#### Local Storage

```javascript
// Save data
await chrome.storage.local.set({
  key: 'value',
  settings: { theme: 'dark', language: 'en' },
  history: [...]
});

// Load data
const data = await chrome.storage.local.get(['key', 'settings']);

// Remove data
await chrome.storage.local.remove('key');

// Clear all
await chrome.storage.local.clear();

// Listen for changes
chrome.storage.onChanged.addListener((changes, area) => {
  if (area === 'local' && changes.settings) {
    // Handle settings change
  }
});
```

#### Storage Quotas

```javascript
// Check storage usage
const { bytesInUse } = await chrome.storage.local.getBytesInUse();

// Quota information
const QUOTA_BYTES = 5242880; // 5MB for local storage
const QUOTA_BYTES_PER_ITEM = 8192; // 8KB per item

// Best practices
const storageUtils = {
  compressData: (data) => {
    // Compress large data before storage
    return JSON.stringify(data);
  },
  
  chunkLargeData: (data, chunkSize = 4000) => {
    // Split large data into chunks
    const chunks = [];
    const json = JSON.stringify(data);
    for (let i = 0; i < json.length; i += chunkSize) {
      chunks.push(json.slice(i, i + chunkSize));
    }
    return chunks;
  }
};
```

### chrome.runtime API

#### Message Passing

```javascript
// Send message from content script to background
chrome.runtime.sendMessage({
  type: 'action-request',
  action: 'summarize',
  data: { text: '...' }
}, (response) => {
  // Handle response
});

// Send message from background to content script
chrome.tabs.sendMessage(tabId, {
  type: 'action-result',
  data: { result: '...' }
});

// Send message to side panel
chrome.runtime.sendMessage({
  type: 'sidepanel-update',
  data: { message: '...' }
});

// Broadcast to all contexts
chrome.runtime.sendMessage({
  type: 'broadcast',
  data: { event: 'settings-changed' }
});
```

#### Message Listeners

```javascript
// Background script listener
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  switch (message.type) {
    case 'process-text':
      // Process text and respond
      processText(message.data).then(result => {
        sendResponse({ success: true, result });
      });
      return true; // Keep message channel open for async response
      
    case 'get-status':
      sendResponse({ status: 'ready', model: 'gemini-nano' });
      break;
      
    default:
      sendResponse({ error: 'Unknown message type' });
  }
});

// Content script listener
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === 'update-ui') {
    updateUI(message.data);
  }
});
```

#### Runtime Information

```javascript
// Get extension info
const manifest = chrome.runtime.getManifest();
const id = chrome.runtime.id;
const url = chrome.runtime.getURL('side_panel.html');

// Get platform info
const platform = chrome.runtime.getPlatformInfo();

// Open options page
chrome.runtime.openOptionsPage();

// Reload extension (development)
chrome.runtime.reload();
```

### chrome.tabs API

#### Tab Management

```javascript
// Get current tab
const [tab] = await chrome.tabs.query({
  active: true,
  currentWindow: true
});

// Get all tabs
const tabs = await chrome.tabs.query({});

// Update tab
await chrome.tabs.update(tabId, {
  url: 'https://example.com',
  active: true
});

// Create new tab
const newTab = await chrome.tabs.create({
  url: 'https://example.com',
  active: true
});

// Execute script in tab
const results = await chrome.scripting.executeScript({
  target: { tabId: tab.id },
  func: () => {
    // Code to execute in tab
    return document.title;
  }
});
```

#### Tab Events

```javascript
// Tab created
chrome.tabs.onCreated.addListener((tab) => {
  console.log('Tab created:', tab.id);
});

// Tab updated
chrome.tabs.onUpdated.addListener((tabId, changeInfo, tab) => {
  if (changeInfo.status === 'complete') {
    // Page loaded
    initializePage(tabId);
  }
});

// Tab removed
chrome.tabs.onRemoved.addListener((tabId, removeInfo) => {
  cleanupTabResources(tabId);
});

// Tab activated
chrome.tabs.onActivated.addListener((activeInfo) => {
  updateActiveTab(activeInfo.tabId);
});
```

### chrome.sidePanel API

#### Side Panel Management

```javascript
// Open side panel
await chrome.sidePanel.open({ tabId });

// Close side panel
await chrome.sidePanel.close({ tabId });

// Set side panel options
await chrome.sidePanel.setOptions({
  tabId,
  path: 'side_panel.html',
  enabled: true
});

// Get side panel state
const panelState = await chrome.sidePanel.getOptions({ tabId });

// Side panel events
chrome.sidePanel.onBehaviorChanged.addListener((details) => {
  console.log('Side panel behavior changed:', details);
});
```

#### Side Panel Communication

```javascript
// From side panel to background
chrome.runtime.sendMessage({
  type: 'sidepanel-action',
  action: 'chat',
  message: 'Hello'
});

// From background to side panel
// Use window.postMessage or chrome.runtime.sendMessage

// Within side panel
window.addEventListener('message', (event) => {
  if (event.data.type === 'update-chat') {
    updateChat(event.data.message);
  }
});
```

### chrome.contextMenus API

#### Context Menu Creation

```javascript
// Create context menu
chrome.contextMenus.create({
  id: 'summarize-text',
  title: 'Summarize with WriteBee',
  contexts: ['selection'],
  onclick: (info, tab) => {
    summarizeSelectedText(info.selectionText, tab);
  }
});

// Create image context menu
chrome.contextMenus.create({
  id: 'describe-image',
  title: 'Describe image with AI',
  contexts: ['image'],
  onclick: (info, tab) => {
    describeImage(info.srcUrl, tab);
  }
});

// Create page context menu
chrome.contextMenus.create({
  id: 'chat-with-page',
  title: 'Chat with this page',
  contexts: ['page'],
  onclick: (info, tab) => {
    openPageChat(tab);
  }
});
```

#### Context Menu Management

```javascript
// Update context menu
chrome.contextMenus.update('summarize-text', {
  title: 'Summarize (WriteBee)',
  enabled: true
});

// Remove context menu
chrome.contextMenus.remove('summarize-text');

// Remove all context menus
chrome.contextMenus.removeAll();

// Context menu clicked event
chrome.contextMenus.onClicked.addListener((info, tab) => {
  switch (info.menuItemId) {
    case 'summarize-text':
      handleSummarize(info.selectionText, tab);
      break;
    case 'describe-image':
      handleImageDescribe(info.srcUrl, tab);
      break;
  }
});
```

### chrome.offscreen API

#### Offscreen Document Management

```javascript
// Create offscreen document
await chrome.offscreen.createDocument({
  url: 'offscreen.html',
  reasons: ['BLOBS'],
  justification: 'Need to process audio blobs'
});

// Check if offscreen document exists
const hasDocument = await chrome.offscreen.hasDocument();

// Close offscreen document
await chrome.offscreen.closeDocument();

// Send message to offscreen document
await chrome.runtime.sendMessage({
  type: 'offscreen-process',
  data: audioBlob
});

// In offscreen document
chrome.runtime.onMessage.addListener((message) => {
  if (message.type === 'offscreen-process') {
    processAudio(message.data);
  }
});
```

## 🔧 WriteBee Public APIs

### AI Service API

#### Text Processing

```javascript
// Initialize AI service
await WriteBee.AI.initialize();

// Check availability
const isAvailable = await WriteBee.AI.isAvailable();

// Process text
const result = await WriteBee.AI.processText(text, action, options);

// Available actions
const actions = {
  SUMMARIZE: 'summarize',
  TRANSLATE: 'translate',
  REWRITE: 'rewrite',
  EXPLAIN: 'explain',
  EXPAND: 'expand',
  GRAMMAR_CHECK: 'grammar-check'
};

// Options structure
const options = {
  language: 'en',           // Target language
  style: 'professional',    // Writing style
  length: 'medium',         // Output length
  format: 'markdown',       // Output format
  temperature: 0.7,         // Creativity level
  maxTokens: 1000           // Maximum tokens
};
```

#### Chat Interface

```javascript
// Start chat session
const session = WriteBee.AI.createChatSession({
  context: 'webpage',      // Context type
  history: [],             // Previous messages
  temperature: 0.7         // Response creativity
});

// Send message
const response = await session.sendMessage('Hello, how are you?');

// Streaming response
const stream = await session.sendMessageStreaming('Tell me about...');
for await (const chunk of stream) {
  console.log(chunk);
}

// Get conversation history
const history = session.getHistory();

// Clear history
session.clearHistory();

// Save session
const saved = session.save();

// Load session
session.load(saved);
```

### RAG Engine API

#### Document Processing

```javascript
// Initialize RAG engine
await WriteBee.RAG.initialize(config);

// Index document
await WriteBee.RAG.indexDocument({
  id: 'doc-1',
  content: 'Document content...',
  metadata: {
    title: 'Document Title',
    source: 'https://example.com',
    language: 'en'
  }
});

// Index webpage
await WriteBee.RAG.indexWebpage(url, options);

// Index PDF
await WriteBee.RAG.indexPDF(file, options);

// Search documents
const results = await WriteBee.RAG.search(query, {
  limit: 10,
  threshold: 0.3,
  filters: {
    language: 'en',
    source: 'web'
  }
});

// Ask question
const answer = await WriteBee.RAG.ask(question, {
  context: 'additional context',
  format: 'detailed'
});

// Clear index
await WriteBee.RAG.clearIndex();

// Get statistics
const stats = await WriteBee.RAG.getStats();
```

#### RAG Configuration

```javascript
const ragConfig = {
  // Chunking
  chunkSize: 300,
  chunkOverlap: 50,
  chunkStrategy: 'semantic',
  
  // Vectorization
  vectorizer: 'tfidf',
  stopWords: ['en', 'es', 'fr'],
  normalize: true,
  
  // Retrieval
  retrievalMethod: 'hybrid',
  similarityMetric: 'cosine',
  maxResults: 10,
  
  // Generation
  contextWindow: 4000,
  includeCitations: true,
  summarizeContext: true,
  
  // Storage
  persistIndex: true,
  storageKey: 'rag-index',
  compression: true
};
```

### Multimodal API

#### Image Processing

```javascript
// Process image
const result = await WriteBee.Multimodal.processImage(image, action, options);

// Available image actions
const imageActions = {
  DESCRIBE: 'describe',
  OCR: 'ocr',
  EXPLAIN: 'explain',
  ANALYZE: 'analyze'
};

// Image options
const imageOptions = {
  detail: 'high',           // Detail level
  format: 'text',          // Output format
  language: 'en',          // Output language
  includeAltText: true,    // Include alt text
  includeKeywords: true    // Include keywords
};

// Get image from URL
const imageResult = await WriteBee.Multimodal.processImageFromURL(url, action, options);

// Get image from file
const fileResult = await WriteBee.Multimodal.processImageFromFile(file, action, options);
```

#### Audio Processing

```javascript
// Transcribe audio
const transcription = await WriteBee.Multimodal.transcribeAudio(audio, options);

// Audio options
const audioOptions = {
  language: 'auto',        // Auto-detect language
  detail: 'high',          // Detail level
  timestamps: true,        // Include timestamps
  punctuate: true,         // Add punctuation
  format: 'text'          // Output format
};

// Record audio
const recorder = WriteBee.Multimodal.createAudioRecorder({
  sampleRate: 16000,
  channels: 1,
  format: 'webm'
});

// Start recording
recorder.start();

// Stop recording and transcribe
const audioBlob = await recorder.stop();
const text = await WriteBee.Multimodal.transcribeAudio(audioBlob);

// Audio utilities
const audioUtils = {
  convertFormat: (audioBlob, targetFormat) => {
    // Convert between audio formats
  },
  
  compressAudio: (audioBlob, quality) => {
    // Compress audio data
  },
  
  extractSegment: (audioBlob, start, end) => {
    // Extract audio segment
  }
};
```

### Storage API

#### Data Management

```javascript
// Save data
await WriteBee.Storage.set(key, value, options);

// Get data
const value = await WriteBee.Storage.get(key, defaultValue);

// Remove data
await WriteBee.Storage.remove(key);

// Clear all data
await WriteBee.Storage.clear();

// List keys
const keys = await WriteBee.Storage.keys();

// Check if key exists
const exists = await WriteBee.Storage.has(key);

// Get storage usage
const usage = await WriteBee.Storage.getUsage();

// Storage options
const storageOptions = {
  compress: true,          // Compress data
  encrypt: false,          // Encrypt data
  ttl: 3600000,           // Time to live (ms)
  priority: 'normal'      // Storage priority
};
```

#### Schema Management

```javascript
// Define schema
const schema = {
  settings: {
    type: 'object',
    properties: {
      theme: { type: 'string', default: 'light' },
      language: { type: 'string', default: 'en' }
    }
  },
  history: {
    type: 'array',
    maxItems: 100
  }
};

// Create storage with schema
const storage = WriteBee.Storage.createWithSchema(schema);

// Validate data against schema
const isValid = storage.validate(key, data);

// Get schema defaults
const defaults = storage.getDefaults();

// Migrate data
await storage.migrate(oldSchema, newSchema);
```

### UI API

#### Toolbar API

```javascript
// Create toolbar
const toolbar = WriteBee.UI.createToolbar(options);

// Toolbar options
const toolbarOptions = {
  position: 'auto',        // Auto-position near selection
  theme: 'light',          // Light/dark theme
  actions: ['summarize', 'translate', 'rewrite'],
  animation: 'fade',       // Show/hide animation
  autoHide: true,          // Auto-hide after timeout
  timeout: 3000            // Auto-hide timeout
};

// Show toolbar
toolbar.show(x, y);

// Hide toolbar
toolbar.hide();

// Update toolbar actions
toolbar.updateActions(['summarize', 'explain']);

// Set toolbar position
toolbar.setPosition(x, y);

// Destroy toolbar
toolbar.destroy();

// Toolbar events
toolbar.on('action-click', (action) => {
  console.log('Action clicked:', action);
});

toolbar.on('show', () => {
  console.log('Toolbar shown');
});

toolbar.on('hide', () => {
  console.log('Toolbar hidden');
});
```

#### Dialog API

```javascript
// Create dialog
const dialog = WriteBee.UI.createDialog(options);

// Dialog types
const dialogTypes = {
  ALERT: 'alert',
  CONFIRM: 'confirm',
  PROMPT: 'prompt',
  CUSTOM: 'custom'
};

// Dialog options
const dialogOptions = {
  type: 'alert',
  title: 'Alert',
  message: 'Message here',
  buttons: ['OK', 'Cancel'],
  defaultButton: 'OK',
  modal: true,
  width: 400,
  height: 300
};

// Show dialog
const result = await dialog.show();

// Close dialog
dialog.close();

// Update dialog content
dialog.update({ message: 'Updated message' });

// Dialog events
dialog.on('close', (result) => {
  console.log('Dialog closed with result:', result);
});

dialog.on('button-click', (button) => {
  console.log('Button clicked:', button);
});
```

## 🔌 Event System API

### Event Publishing

```javascript
// Publish event
WriteBee.Events.publish(eventName, data, options);

// Event options
const eventOptions = {
  async: true,            // Async event handling
  priority: 'normal',     // Event priority
  bubble: true,           // Bubble through contexts
  persist: false          // Persist for late subscribers
};

// Common events
const Events = {
  TEXT_SELECTED: 'text-selected',
  AI_RESPONSE: 'ai-response',
  CHAT_MESSAGE: 'chat-message',
  SETTINGS_CHANGED: 'settings-changed',
  MODEL_READY: 'model-ready',
  ERROR: 'error'
};
```

### Event Subscription

```javascript
// Subscribe to event
const unsubscribe = WriteBee.Events.subscribe(eventName, handler, options);

// Handler function
const handler = (data, metadata) => {
  console.log('Event received:', data);
  console.log('Metadata:', metadata);
};

// Subscription options
const subscriptionOptions = {
  once: false,            // Only trigger once
  context: 'content',     // Context filter
  filter: (data) => true  // Data filter
};

// Unsubscribe
unsubscribe();

// Subscribe once
WriteBee.Events.once(eventName, handler);

// Subscribe with filter
WriteBee.Events.subscribeWithFilter(eventName, handler, filter);

// Get event history
const history = WriteBee.Events.getHistory(eventName, limit);
```

### Event Contexts

```javascript
// Context types
const Contexts = {
  CONTENT: 'content',      // Content script
  BACKGROUND: 'background', // Background script
  SIDE_PANEL: 'side-panel', // Side panel
  ALL: 'all'              // All contexts
};

// Cross-context events
WriteBee.Events.publishCrossContext(eventName, data, {
  targetContexts: ['content', 'side-panel'],
  includeSender: true
});

// Context-specific subscription
WriteBee.Events.subscribeInContext(eventName, handler, {
  context: 'side-panel',
  receiveFrom: ['content', 'background']
});

// Event bridging
WriteBee.Events.bridgeContexts(sourceContext, targetContext, {
  events: ['text-selected', 'ai-response'],
  transform: (data) => data // Optional transformation
});
```

## 🛡️ Security API

### Permission Management

```javascript
// Check permissions
const permissions = await WriteBee.Security.checkPermissions();

// Request permissions
const granted = await WriteBee.Security.requestPermissions(permissions);

// Permission types
const PermissionTypes = {
  AI: 'ai-language-model-origin-trial',
  STORAGE: 'storage',
  CONTEXT_MENUS: 'contextMenus',
  SIDE_PANEL: 'sidePanel',
  OFFScreen: 'offscreen'
};

// Validate permissions
const isValid = WriteBee.Security.validatePermissions(required, granted);

// Permission events
WriteBee.Security.onPermissionChanged((changes) => {
  console.log('Permissions changed:', changes);
});

// Get permission status
const status = WriteBee.Security.getPermissionStatus(permission);
```

### Data Security

```javascript
// Encrypt data
const encrypted = await WriteBee.Security.encrypt(data, key);

// Decrypt data
const decrypted = await WriteBee.Security.decrypt(encrypted, key);

// Hash data
const hash = await WriteBee.Security.hash(data, algorithm);

// Generate key
const key = await WriteBee.Security.generateKey(options);

// Sanitize input
const sanitized = WriteBee.Security.sanitize(input, rules);

// Security rules
const securityRules = {
  maxInputLength: 10000,
  allowedTags: ['b', 'i', 'u', 'code'],
  allowedProtocols: ['http', 'https'],
  sanitizeUrls: true
};

// Validate data
const validation = WriteBee.Security.validate(data, schema);
```

## 📊 Analytics API

### Usage Tracking

```javascript
// Track event
WriteBee.Analytics.track(event, properties, options);

// Event properties
const properties = {
  action: 'summarize',
  length: 1000,
  language: 'en',
  platform: 'gmail'
};

// Analytics options
const analyticsOptions = {
  anonymize: true,        // Anonymize user data
  sampleRate: 1.0,        // Sampling rate
  immediate: false,       // Send immediately
  batchSize: 10           // Batch size for sending
};

// Common events
const AnalyticsEvents = {
  AI_ACTION: 'ai_action',
  CHAT_MESSAGE: 'chat_message',
  PDF_PROCESSED: 'pdf_processed',
  IMAGE_ANALYZED: 'image_analyzed',
  ERROR_OCCURRED: 'error_occurred'
};

// Get analytics data
const data = await WriteBee.Analytics.getData(timeRange, filters);

// Clear analytics
await WriteBee.Analytics.clear();

// Analytics configuration
WriteBee.Analytics.configure({
  enabled: true,
  endpoint: 'https://analytics.example.com',
  flushInterval: 60000
});
```

## 🚨 Error Handling API

### Error Types

```javascript
// Custom error types
class WriteBeeError extends Error {
  constructor(message, code, details = {}) {
    super(message);
    this.name = 'WriteBeeError';
    this.code = code;
    this.details = details;
    this.timestamp = Date.now();
  }
}

// Error codes
const ErrorCodes = {
  AI_UNAVAILABLE: 'AI_UNAVAILABLE',
  NETWORK_ERROR: 'NETWORK_ERROR',
  PERMISSION_DENIED: 'PERMISSION_DENIED',
  INVALID_INPUT: 'INVALID_INPUT',
  STORAGE_FULL: 'STORAGE_FULL',
  TIMEOUT: 'TIMEOUT'
};

// Create error
const error = new WriteBeeError(
  'AI service unavailable',
  ErrorCodes.AI_UNAVAILABLE,
  { model: 'gemini-nano', requiredVersion: '138' }
);
```

### Error Recovery

```javascript
// Retry with exponential backoff
const result = await WriteBee.Error.retry(operation, {
  maxRetries: 3,
  backoffFactor: 2,
  initialDelay: 1000
});

// Fallback strategy
const result = await WriteBee.Error.withFallback(primaryOperation, {
  fallback: secondaryOperation,
  shouldFallback: (error) => error.code === 'AI_UNAVAILABLE'
});

// Circuit breaker
const circuitBreaker = WriteBee.Error.createCircuitBreaker(operation, {
  failureThreshold: 5,
  resetTimeout: 60000,
  halfOpenMaxAttempts: 3
});

const result = await circuitBreaker.execute();
```

## 📝 API Versioning

### Version Information

```javascript
// Get API version
const version = WriteBee.getVersion();

// Version structure
const versionInfo = {
  major: 1,
  minor: 2,
  patch: 0,
  build: '20240101',
  compatibility: {
    chrome: '>=138',
    manifest: 'v3'
  }
};

// Check compatibility
const compatible = WriteBee.checkCompatibility(requirements);

// Migration helpers
const migration = WriteBee.Migration.fromVersion('1.1').toVersion('1.2');

// Deprecation warnings
WriteBee.deprecate('oldMethod', 'Use newMethod instead', '2.0');
```

---

**API Usage Guidelines**:
1. Always check API availability before use
2. Handle errors appropriately
3. Use appropriate timeouts for async operations
4. Clean up resources when done
5. Follow Chrome extension best practices

For more detailed information on specific APIs, refer to the Chrome Extension documentation and individual module documentation.