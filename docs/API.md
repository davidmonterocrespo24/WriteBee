# WriteBee API Documentation

## Overview

WriteBee is a Chrome extension built with Manifest V3 that provides on-device AI capabilities. This document describes the internal APIs and module structure for developers.

## Core Modules

### 1. AI Service (`modules/aiService.js`)

The central AI processing module that interfaces with Chrome's AI APIs.

#### Key Functions:

```javascript
// Initialize AI model
async initializeModel()

// Text processing functions
async summarizeText(text, options)
async translateText(text, targetLanguage)
async rewriteText(text, style)
async explainText(text, complexity)
async expandText(text, detailLevel)
async generateText(prompt, options)

// Chat functions
async chatWithContext(prompt, context)
async chatWithPage(prompt, pageContent)
```

#### Options:
- `length`: 'short' | 'medium' | 'long'
- `tone`: 'professional' | 'casual' | 'formal' | 'creative'
- `format`: 'markdown' | 'plain' | 'html'
- `language`: ISO language code

### 2. RAG Engine (`modules/ragEngine.js`)

Retrieval-Augmented Generation engine for contextual question answering.

#### Key Functions:

```javascript
// Initialize and index content
async initializeRAG()
async indexContent(content, metadata)

// Search and retrieval
async searchRelevantChunks(query, options)
async getContextForQuery(query, maxChunks)

// PDF processing
async indexPDF(pdfFile)
async extractPDFText(pdfFile)
```

#### Configuration:
- Chunk size: 300 words
- Overlap: 50 words
- Scoring: 60% semantic + 40% keyword
- Languages supported: 6 languages with stop words

### 3. Platform Integrations

#### Gmail (`modules/gmail.js`)
```javascript
// Detect Gmail compose window
detectGmailCompose()

// Inject AI button
injectAIButton()

// Generate email content
generateEmail(template, options)
```

#### Outlook (`modules/outlook.js`)
```javascript
// Detect Outlook compose window
detectOutlookCompose()

// Similar API to Gmail
```

#### LinkedIn (`modules/linkedin.js`)
```javascript
// Post generation
generatePost(contentType, options)

// Comment assistance
generateComment(context, options)
```

### 4. Multimodal Processing (`modules/multimodal.js`)

Handles image and audio processing.

#### Image Functions:
```javascript
// Analyze image
async analyzeImage(imageBlob, action)

// Extract text (OCR)
async extractTextFromImage(imageBlob)

// Describe image
async describeImage(imageBlob, detailLevel)
```

#### Audio Functions:
```javascript
// Record audio
async startRecording()
async stopRecording()

// Transcribe audio
async transcribeAudio(audioBlob)
```

### 5. Grammar Checker (`modules/grammarChecker.js`)

Advanced grammar checking using Chrome's Proofreader API.

```javascript
// Check text for errors
async checkGrammar(text)

// Get suggestions
async getSuggestions(text, errorType)

// Apply corrections
async applyCorrections(text, corrections)
```

## Storage API

WriteBee uses Chrome's storage API for persistence:

```javascript
// Save data
chrome.storage.local.set({ key: value })

// Load data
chrome.storage.local.get(['key'])

// Clear data
chrome.storage.local.clear()
```

## Message Passing

Communication between extension components:

```javascript
// Send message
chrome.runtime.sendMessage({ type: 'action', data: payload })

// Receive message
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  // Handle message
})
```

## Event System

### Content Script Events
- `text-selected`: When user selects text
- `image-hovered`: When user hovers over image
- `page-loaded`: When page finishes loading

### Side Panel Events
- `chat-message`: New chat message
- `prompt-selected`: Prompt selected from library
- `file-uploaded`: File uploaded for processing

## Error Handling

All API functions return standardized error objects:

```javascript
{
  success: boolean,
  data: any,
  error: {
    code: string,
    message: string,
    details: any
  }
}
```

## Configuration

### Manifest Settings (`manifest.json`)
- Permissions required
- Content scripts
- Background service worker
- Side panel configuration

### User Settings
- Language preferences
- Output formatting
- Platform integrations
- Privacy settings

## Extension Lifecycle

1. **Installation**: Model download and initialization
2. **Activation**: Service worker starts
3. **Content Injection**: Scripts injected into pages
4. **User Interaction**: Toolbar, side panel, context menus
5. **Background Processing**: AI model, RAG indexing
6. **Cleanup**: Storage management, error recovery

## Performance Considerations

- **Memory**: Large documents chunked for processing
- **CPU**: AI operations run in background
- **Storage**: Local storage for prompts and history
- **Network**: Initial model download only

## Security & Privacy

- All processing on-device
- No data sent to external servers
- Local storage encryption
- Permission-based access control

## Testing

### Unit Tests
```javascript
// Test AI functions
testSummarization()
testTranslation()
testGrammarCheck()

// Test RAG engine
testIndexing()
testRetrieval()
testPDFProcessing()
```

### Integration Tests
- Platform integration tests
- Cross-browser compatibility
- Performance benchmarks

## Contributing

See [DEVELOPER_GUIDE.md](../DEVELOPER_GUIDE.md) for contribution guidelines.

## Version History

### v1.2
- Prompt library integration
- Enhanced image actions
- Improved error handling

### v1.1
- RAG engine implementation
- Multimodal capabilities
- Platform integrations

### v1.0
- Core text processing
- Basic chat functionality
- Initial platform support