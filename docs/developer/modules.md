# Module Reference

This document provides detailed documentation for all WriteBee modules, their APIs, and how they interact with each other.

## 📦 Module Architecture Overview

WriteBee follows a modular architecture where each major feature is implemented as a separate module. Modules are loaded dynamically by `content.js` and communicate through a shared event system.

```
┌─────────────────────────────────────────────────────────────┐
│                    Content Script (content.js)              │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   AI     │  │   RAG    │  │ Multimod │  │   PDF    │   │
│  │ Service  │  │ Engine   │  │    al    │  │ Processor│   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│         │            │             │             │          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Platform │  │  Tools   │  │   UI     │  │  Utils   │   │
│  │  Integr. │  │          │  │ Modules  │  │          │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## 🔧 Core Modules

### AI Service (`modules/ai.js`)

The central AI processing module that interfaces with Chrome's AI API.

#### Key Functions

```javascript
/**
 * Initialize AI service
 * @returns {Promise<boolean>} Success status
 */
async function initializeAIService()

/**
 * Check if AI is available
 * @returns {Promise<boolean>} AI availability
 */
async function isAIAvailable()

/**
 * Process text with AI
 * @param {string} text - Input text
 * @param {string} action - Action type (summarize, translate, etc.)
 * @param {Object} options - Processing options
 * @returns {Promise<string>} Processed result
 */
async function processText(text, action, options = {})

/**
 * Chat with AI
 * @param {string} message - User message
 * @param {Array} history - Conversation history
 * @param {Object} context - Additional context
 * @returns {Promise<string>} AI response
 */
async function chat(message, history = [], context = {})
```

#### Configuration Options

```javascript
const aiConfig = {
  // Model settings
  model: 'gemini-nano',
  maxTokens: 4096,
  temperature: 0.7,
  
  // Action-specific prompts
  prompts: {
    summarize: 'Summarize the following text...',
    translate: 'Translate to {language}...',
    rewrite: 'Rewrite in a {style} style...',
    explain: 'Explain this concept...',
    expand: 'Expand on this idea...'
  },
  
  // Error handling
  retryAttempts: 3,
  timeout: 30000
};
```

### RAG Engine (`modules/ragEngine.js`)

Retrieval-Augmented Generation engine for contextual question answering.

#### Key Functions

```javascript
/**
 * Initialize RAG engine
 * @param {Object} config - Engine configuration
 */
function initializeRAG(config = {})

/**
 * Index content for retrieval
 * @param {string} content - Content to index
 * @param {string} source - Source identifier
 * @param {Object} metadata - Additional metadata
 * @returns {Promise<void>}
 */
async function indexContent(content, source, metadata = {})

/**
 * Search indexed content
 * @param {string} query - Search query
 * @param {number} limit - Maximum results
 * @returns {Promise<Array>} Relevant chunks
 */
async function searchContent(query, limit = 5)

/**
 * Generate answer using RAG
 * @param {string} question - User question
 * @param {Object} context - Additional context
 * @returns {Promise<string>} Generated answer
 */
async function generateAnswer(question, context = {})
```

#### RAG Configuration

```javascript
const ragConfig = {
  // Chunking settings
  chunkSize: 300,      // words per chunk
  chunkOverlap: 50,    // overlapping words
  
  // Vectorization
  vectorizer: 'tfidf',
  stopWords: ['en', 'es', 'fr', 'de', 'it', 'pt'],
  
  // Scoring weights
  weights: {
    semantic: 0.6,     // TF-IDF similarity
    keyword: 0.4       // Exact keyword matches
  },
  
  // Retrieval settings
  maxResults: 10,
  similarityThreshold: 0.3
};
```

### Multimodal Module (`modules/multimodal.js`)

Handles image and audio processing using Chrome's multimodal API.

#### Key Functions

```javascript
/**
 * Process image with AI
 * @param {Blob} imageBlob - Image data
 * @param {string} action - Action type (describe, ocr, explain)
 * @param {Object} options - Processing options
 * @returns {Promise<string>} Processing result
 */
async function processImage(imageBlob, action, options = {})

/**
 * Transcribe audio
 * @param {Blob} audioBlob - Audio data
 * @param {Object} options - Transcription options
 * @returns {Promise<string>} Transcribed text
 */
async function transcribeAudio(audioBlob, options = {})

/**
 * Check multimodal capabilities
 * @returns {Promise<Object>} Capabilities object
 */
async function checkMultimodalCapabilities()
```

#### Image Processing Options

```javascript
const imageOptions = {
  // OCR settings
  ocr: {
    language: 'auto',
    detail: 'high',
    format: 'text'
  },
  
  // Description settings
  describe: {
    detail: 'detailed',
    includeAltText: true,
    includeKeywords: true
  },
  
  // Explanation settings
  explain: {
    complexity: 'simple',
    includeExamples: true
  }
};
```

### PDF Processor (`modules/pdf.js`)

Extracts and processes text from PDF files using multiple methods.

#### Key Functions

```javascript
/**
 * Extract text from PDF
 * @param {File} pdfFile - PDF file
 * @param {Object} options - Extraction options
 * @returns {Promise<string>} Extracted text
 */
async function extractTextFromPDF(pdfFile, options = {})

/**
 * Process PDF for RAG indexing
 * @param {File} pdfFile - PDF file
 * @returns {Promise<Object>} Processed PDF data
 */
async function processPDFForRAG(pdfFile)

/**
 * Get PDF metadata
 * @param {File} pdfFile - PDF file
 * @returns {Promise<Object>} PDF metadata
 */
async function getPDFMetadata(pdfFile)
```

#### PDF Extraction Methods

```javascript
const pdfMethods = {
  // Primary: PDF.js (most accurate)
  pdfjs: {
    workerSrc: 'libs/pdf.worker.js',
    maxPages: 100,
    textContent: true
  },
  
  // Secondary: Regex extraction
  regex: {
    patterns: [
      /\(([^)]+)\)/g,      // PDF text objects
      /<</g,              // Dictionary markers
      /\/[A-Za-z]+/g      // PDF operators
    ]
  },
  
  // Fallback: FileReader
  filereader: {
    encoding: 'utf-8',
    chunkSize: 65536
  }
};
```

## 🎯 Platform Integration Modules

### Gmail Integration (`modules/gmail.js`)

#### Key Functions

```javascript
/**
 * Initialize Gmail integration
 * @returns {Promise<boolean>} Success status
 */
async function initializeGmail()

/**
 * Detect Gmail compose window
 * @returns {Promise<HTMLElement|null>} Compose element
 */
async function detectComposeWindow()

/**
 * Inject AI composer into Gmail
 * @param {HTMLElement} composeElement - Gmail compose element
 */
function injectAIComposer(composeElement)

/**
 * Generate email with AI
 * @param {string} description - Email description
 * @param {Object} options - Email options
 * @returns {Promise<string>} Generated email
 */
async function generateEmail(description, options = {})
```

### YouTube Integration (`modules/youtube.js`)

#### Key Functions

```javascript
/**
 * Initialize YouTube integration
 * @returns {Promise<boolean>} Success status
 */
async function initializeYouTube()

/**
 * Extract video captions
 * @param {string} videoId - YouTube video ID
 * @returns {Promise<string>} Video captions
 */
async function extractCaptions(videoId)

/**
 * Generate video summary
 * @param {string} captions - Video captions
 * @param {Object} options - Summary options
 * @returns {Promise<string>} Video summary
 */
async function generateVideoSummary(captions, options = {})

/**
 * Inject summary panel
 * @param {HTMLElement} playerContainer - YouTube player container
 */
function injectSummaryPanel(playerContainer)
```

### LinkedIn Integration (`modules/linkedin.js`)

#### Key Functions

```javascript
/**
 * Initialize LinkedIn integration
 */
function initializeLinkedIn()

/**
 * Detect post composition area
 * @returns {HTMLElement|null} Post composition element
 */
function detectPostComposer()

/**
 * Generate LinkedIn post
 * @param {string} topic - Post topic
 * @param {Object} options - Post options
 * @returns {Promise<string>} Generated post
 */
async function generatePost(topic, options = {})

/**
 * Generate professional comment
 * @param {string} postContent - Original post content
 * @param {Object} options - Comment options
 * @returns {Promise<string>} Generated comment
 */
async function generateComment(postContent, options = {})
```

## 🛠️ Utility Modules

### Toolbar Module (`modules/toolbar.js`)

#### Key Functions

```javascript
/**
 * Create floating toolbar
 * @param {Object} selection - Text selection data
 * @returns {HTMLElement} Toolbar element
 */
function createToolbar(selection)

/**
 * Show toolbar at position
 * @param {HTMLElement} toolbar - Toolbar element
 * @param {number} x - X coordinate
 * @param {number} y - Y coordinate
 */
function showToolbar(toolbar, x, y)

/**
 * Hide toolbar
 * @param {HTMLElement} toolbar - Toolbar element
 */
function hideToolbar(toolbar)

/**
 * Update toolbar actions
 * @param {HTMLElement} toolbar - Toolbar element
 * @param {Array} actions - Available actions
 */
function updateToolbarActions(toolbar, actions)
```

### Dialog Module (`modules/dialog.js`)

#### Key Functions

```javascript
/**
 * Create modal dialog
 * @param {Object} options - Dialog options
 * @returns {Promise<any>} Dialog result
 */
async function createDialog(options)

/**
 * Show notification
 * @param {string} message - Notification message
 * @param {string} type - Notification type (info, success, error, warning)
 * @param {number} duration - Display duration in ms
 */
function showNotification(message, type = 'info', duration = 3000)

/**
 * Create loading indicator
 * @param {string} message - Loading message
 * @returns {Object} Loading controller
 */
function createLoadingIndicator(message)

/**
 * Create confirmation dialog
 * @param {string} message - Confirmation message
 * @param {Object} options - Dialog options
 * @returns {Promise<boolean>} User confirmation
 */
async function confirm(message, options = {})
```

### Storage Module (`modules/storage.js`)

#### Key Functions

```javascript
/**
 * Save data to storage
 * @param {string} key - Storage key
 * @param {any} value - Value to store
 * @returns {Promise<void>}
 */
async function saveData(key, value)

/**
 * Load data from storage
 * @param {string} key - Storage key
 * @param {any} defaultValue - Default value if not found
 * @returns {Promise<any>} Stored value
 */
async function loadData(key, defaultValue = null)

/**
 * Remove data from storage
 * @param {string} key - Storage key
 * @returns {Promise<void>}
 */
async function removeData(key)

/**
 * Clear all storage
 * @returns {Promise<void>}
 */
async function clearStorage()
```

## 🔌 Module Communication

### Event System

Modules communicate through a custom event system:

```javascript
// Subscribe to events
eventSystem.subscribe('text-selected', (data) => {
  // Handle text selection
});

// Publish events
eventSystem.publish('ai-response', {
  action: 'summarize',
  result: 'Summary text...',
  timestamp: Date.now()
});

// Unsubscribe
const unsubscribe = eventSystem.subscribe('event', handler);
unsubscribe();
```

### Message Passing

Between content scripts and side panel:

```javascript
// Send message
chrome.runtime.sendMessage({
  type: 'process-text',
  data: {
    text: selectedText,
    action: 'summarize'
  }
});

// Receive message
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === 'ai-result') {
    // Handle AI result
    displayResult(message.data);
  }
});
```

## 🧪 Module Testing

### Test Structure

```javascript
// Example test for AI module
describe('AI Module', () => {
  beforeEach(() => {
    // Setup
    aiModule.initialize();
  });

  test('summarize function works', async () => {
    const text = 'Long text to summarize...';
    const result = await aiModule.summarize(text);
    
    expect(result).toBeDefined();
    expect(result.length).toBeLessThan(text.length);
  });

  test('handles errors gracefully', async () => {
    await expect(aiModule.summarize('')).rejects.toThrow();
  });
});
```

### Mocking Dependencies

```javascript
// Mock Chrome AI API for testing
const mockChromeAI = {
  languageModel: {
    create: jest.fn().mockResolvedValue({
      prompt: jest.fn().mockResolvedValue('Mock AI response')
    })
  }
};

global.chrome = { ai: mockChromeAI };
```

## 🔄 Module Lifecycle

### Initialization Order

1. **Core modules** (ai.js, storage.js)
2. **UI modules** (toolbar.js, dialog.js)
3. **Feature modules** (ragEngine.js, multimodal.js)
4. **Platform modules** (gmail.js, youtube.js)

### Cleanup Procedures

```javascript
// Module cleanup example
function cleanupModule() {
  // Remove event listeners
  eventSystem.unsubscribeAll();
  
  // Clear timers
  clearTimeout(timeoutId);
  clearInterval(intervalId);
  
  // Remove DOM elements
  if (toolbarElement) {
    toolbarElement.remove();
  }
  
  // Clear module state
  moduleState = null;
}
```

## 📊 Module Performance

### Performance Monitoring

```javascript
// Performance tracking
const performanceTracker = {
  start: (module, action) => {
    const startTime = performance.now();
    return {
      end: () => {
        const duration = performance.now() - startTime;
        console.log(`${module}.${action}: ${duration}ms`);
        return duration;
      }
    };
  }
};

// Usage
const tracker = performanceTracker.start('ai', 'summarize');
const result = await aiModule.summarize(text);
const duration = tracker.end();
```

### Memory Management

- Clear large arrays after use
- Use weak references where appropriate
- Implement cleanup on page unload
- Monitor storage usage

## 🚨 Error Handling

### Module Error Types

```javascript
const ErrorTypes = {
  AI_UNAVAILABLE: 'AI service unavailable',
  NETWORK_ERROR: 'Network request failed',
  PERMISSION_DENIED: 'Permission denied',
  INVALID_INPUT: 'Invalid input provided',
  TIMEOUT: 'Operation timed out',
  STORAGE_FULL: 'Storage quota exceeded'
};
```

### Error Recovery Strategies

```javascript
async function withRetry(operation, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      if (attempt === maxRetries) throw error;
      
      // Exponential backoff
      await new Promise(resolve => 
        setTimeout(resolve, Math.pow(2, attempt) * 1000)
      );
    }
  }
}
```

## 📚 Module Documentation Standards

### JSDoc Requirements

```javascript
/**
 * Brief description of function
 * 
 * @param {Type} paramName - Parameter description
 * @param {Object} [options] - Optional parameter
 * @param {string} [options.prop] - Option property
 * @returns {Promise<Type>} Return value description
 * @throws {ErrorType} Error description
 * @example
 * // Example usage
 * const result = await functionName(param, options);
 */
```

### Code Examples

Each module should include:
1. Basic usage example
2. Configuration options
3. Error handling example
4. Integration example

---

**Module Development Guidelines**:
- Keep modules focused on single responsibility
- Document all public APIs
- Include error handling
- Add performance considerations
- Provide usage examples

For more details on specific modules, check their individual source files and inline documentation.