# Architecture Overview

This document describes the system architecture of WriteBee, a Chrome extension that provides on-device AI capabilities using Chrome's built-in AI APIs.

## 🏗️ System Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Chrome Browser                            │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Content   │  │   Side      │  │   Background        │ │
│  │   Scripts   │◄─┤   Panel     │  │   Service Worker    │ │
│  │             │  │             │  │                     │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
│         │                 │                    │            │
│         ▼                 ▼                    ▼            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Web Pages │  │   HTML/CSS  │  │   Chrome APIs       │ │
│  │   (DOM)     │  │   UI        │  │   (ai, storage,     │ │
│  │             │  │             │  │    messaging)       │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Core Components

1. **Content Scripts** (`content.js`, `modules/*.js`)
   - Injected into web pages
   - Handle text selection, floating toolbar
   - Platform-specific integrations
   - Communicate with side panel

2. **Side Panel** (`side_panel.html`, `side_panel.js`)
   - Main user interface
   - Chat interface
   - Settings management
   - Result display

3. **Background Service Worker** (`background.js`)
   - Extension lifecycle management
   - Message routing
   - Offscreen document management
   - Permission handling

4. **Modules** (`modules/` directory)
   - Feature-specific implementations
   - Reusable components
   - Platform integrations
   - AI service wrappers

## 🔄 Data Flow

### Text Processing Flow

```
1. User selects text on webpage
   ↓
2. Content script detects selection
   ↓
3. Floating toolbar appears
   ↓
4. User clicks action (e.g., "Summarize")
   ↓
5. Content script sends message to side panel
   ↓
6. Side panel sends request to AI service
   ↓
7. AI service processes using chrome.ai API
   ↓
8. Results streamed back to side panel
   ↓
9. Side panel displays formatted results
```

### Chat Flow

```
1. User types message in side panel
   ↓
2. Side panel checks context:
   - Current webpage (if "Chat with page")
   - Uploaded PDF
   - Conversation history
   ↓
3. Builds prompt with context
   ↓
4. Sends to AI service via chrome.ai
   ↓
5. Streams response back
   ↓
6. Updates chat history
   ↓
7. Stores in chrome.storage.local
```

### RAG (Retrieval-Augmented Generation) Flow

```
1. User asks question about webpage/PDF
   ↓
2. RAG engine extracts page content
   ↓
3. Splits into chunks (300 words, 50 overlap)
   ↓
4. Creates TF-IDF vectors for each chunk
   ↓
5. Vectorizes user question
   ↓
6. Calculates hybrid similarity scores:
   - 60% semantic (cosine similarity)
   - 40% keyword matching
   ↓
7. Retrieves top-k relevant chunks
   ↓
8. Builds context from retrieved chunks
   ↓
9. Sends context + question to AI
   ↓
10. Returns answer with citations
```

## 📁 Module Architecture

### Module Structure

```
modules/
├── ai.js                    # Core AI service wrapper
├── aiService.js             # Advanced AI operations
├── ragEngine.js             # RAG implementation
├── multimodal.js            # Image/audio processing
├── pdf.js                   # PDF text extraction
├── webChat.js               # Web page chat
├── promptLibrary.js         # Prompt management
├── grammarChecker.js        # Grammar checking
├── proofreaderService.js    # Chrome Proofreader API
├── languageDetector.js      # Language detection
├── ocr.js                   # Optical Character Recognition
├── imageActions.js          # Image processing actions
├── microphonePermission.js  # Audio recording
├── markdown.js              # Markdown rendering
├── dialog.js                # Modal dialogs
├── actions.js               # Text actions
├── toolbar.js               # Floating toolbar
├── toolbarConfig.js         # Toolbar configuration
├── menus.js                 # Context menus
├── floatButton.js           # Floating action buttons
├── floatButtons.js          # Platform-specific buttons
├── gmail.js                 # Gmail integration
├── outlook.js               # Outlook integration
├── youtube.js               # YouTube integration
├── google.js                # Google Search integration
├── github.js                # GitHub integration
├── linkedin.js              # LinkedIn integration
├── twitter.js               # Twitter/X integration
├── whatsapp.js              # WhatsApp Web integration
└── beeAvatar.js             # Avatar generation
```

### Key Modules Explained

#### `ai.js` - Core AI Service
- Wrapper around `chrome.ai` API
- Handles model availability checks
- Manages prompt construction
- Error handling and fallbacks
- Streaming response processing

#### `ragEngine.js` - RAG Implementation
- **TF-IDF Vectorization**: Custom implementation in JavaScript
- **Chunking**: 300-word chunks with 50-word overlap
- **Hybrid Scoring**: 60% semantic + 40% keyword matching
- **Multi-language Support**: Stop words for 6 languages
- **Caching**: Vector cache for performance

#### `multimodal.js` - Image/Audio Processing
- Image analysis using `LanguageModel` API
- Audio recording and transcription
- File format handling
- Permission management
- Fallback strategies

#### `pdf.js` - PDF Processing
- **PDF.js integration**: Primary extraction method
- **Regex fallback**: Pattern-based extraction
- **FileReader fallback**: Binary content analysis
- **Chunking**: Document segmentation for RAG
- **Metadata extraction**: Title, author, page count

#### `webChat.js` - Web Page Chat
- Page content extraction
- Link analysis and following
- Context building
- Conversation management
- Source citation generation

## 🗃️ Data Storage Architecture

### Storage Strategy

```
chrome.storage.local
├── settings/               # User preferences
│   ├── language
│   ├── outputFormat
│   ├── platformIntegrations
│   └── performance
├── prompts/               # Prompt library
│   ├── system/
│   ├── custom/
│   └── favorites/
├── conversations/         # Chat history
│   ├── {timestamp}-{id}/
│   ├── metadata.json
│   └── recent.json
├── cache/                # Performance cache
│   ├── vectors/          # TF-IDF vectors
│   ├── summaries/        # Page summaries
│   └── transcripts/      # YouTube transcripts
└── analytics/            # Usage analytics (opt-in)
    ├── featureUsage
    ├── errorLogs
    └── performance
```

### Storage Limits and Optimization

**Chrome Storage Limits**:
- `local`: 10MB per extension
- `sync`: 100KB per item, 512KB total (with sync)

**Optimization Strategies**:
1. **Compression**: JSON compression for large data
2. **Eviction**: LRU cache for vectors/summaries
3. **Chunking**: Split large conversations
4. **Cleanup**: Regular cleanup of old data
5. **Selective Storage**: Only store essential data

### Data Privacy

**Local-Only Storage**:
- All data stored locally in browser
- No cloud synchronization
- No external API calls for storage
- User controls data deletion

**Sensitive Data Handling**:
- No personal data collection
- Optional analytics (opt-in)
- Clear data options in settings
- Export/import functionality

## 🔌 API Architecture

### Chrome APIs Used

**Core APIs**:
- `chrome.ai` - On-device AI model access
- `chrome.storage` - Local data storage
- `chrome.runtime` - Extension messaging
- `chrome.tabs` - Tab management
- `chrome.scripting` - Content script injection

**UI APIs**:
- `chrome.sidePanel` - Side panel management
- `chrome.action` - Extension icon actions
- `chrome.contextMenus` - Right-click menus
- `chrome.offscreen` - Background document creation

**Platform APIs**:
- `chrome.webRequest` - Network interception (limited)
- `chrome.declarativeNetRequest` - Request modification
- `chrome.permissions` - Dynamic permission requests

### Internal API Design

**Message Passing System**:

```javascript
// Content script to side panel
chrome.runtime.sendMessage({
  type: 'TEXT_ACTION',
  action: 'summarize',
  text: selectedText,
  context: pageContext
});

// Side panel to background
chrome.runtime.sendMessage({
  type: 'AI_REQUEST',
  prompt: constructedPrompt,
  options: aiOptions
});

// Response handling
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  switch(message.type) {
    case 'AI_RESPONSE':
      handleAIResponse(message.data);
      break;
    case 'ERROR':
      handleError(message.error);
      break;
  }
});
```

**Event-Driven Architecture**:
- Custom events for module communication
- Pub/Sub pattern for loose coupling
- Event delegation for performance
- Error events for centralized handling

### Error Handling Architecture

**Error Types**:
1. **AI Errors**: Model unavailable, resource limits
2. **Network Errors**: Failed requests, timeouts
3. **Permission Errors**: Missing permissions, denied access
4. **Data Errors**: Storage failures, corrupted data
5. **UI Errors**: Rendering failures, user input errors

**Error Handling Strategy**:
- Centralized error logging
- User-friendly error messages
- Automatic retry for transient errors
- Fallback mechanisms
- Error reporting (opt-in)

## 🚀 Performance Architecture

### Optimization Strategies

**Lazy Loading**:
- Modules loaded on demand
- AI model initialized on first use
- Heavy resources loaded as needed
- Progressive enhancement

**Caching Strategy**:
- **Memory Cache**: Frequently used data
- **Storage Cache**: Processed results
- **Vector Cache**: TF-IDF vectors
- **Template Cache**: Prompt templates

**Resource Management**:
- **Connection Pooling**: Reuse connections
- **Memory Management**: Clean up unused resources
- **GPU Utilization**: Hardware acceleration
- **Background Processing**: Offload heavy tasks

### Performance Monitoring

**Metrics Tracked**:
- AI response time
- Memory usage
- Storage usage
- UI rendering time
- Network latency (where applicable)

**Performance Budgets**:
- AI response: < 5 seconds (first), < 2 seconds (subsequent)
- UI updates: < 100ms
- Storage operations: < 50ms
- Page load impact: < 10% CPU increase

## 🔒 Security Architecture

### Security Principles

1. **Least Privilege**: Minimum permissions required
2. **Local Processing**: No data leaves device
3. **Input Validation**: All inputs sanitized
4. **Content Security**: Strict CSP policies
5. **Secure Communication**: Message validation

### Security Measures

**Content Security Policy (CSP)**:
```
script-src 'self';
object-src 'none';
style-src 'self' 'unsafe-inline';
img-src 'self' data: https:;
media-src 'self' data:;
connect-src 'self';
```

**Input Sanitization**:
- HTML escaping for user inputs
- JSON validation for messages
- URL validation for links
- File type validation for uploads

**Permission Model**:
- Minimal host permissions
- Optional permissions requested when needed
- Clear permission explanations
- User control over permissions

## 📈 Scalability Architecture

### Horizontal Scaling

**Module Independence**:
- Each module can be updated independently
- New platforms can be added without affecting core
- Features can be enabled/disabled per user

**Configuration-Driven**:
- Toolbar actions configurable
- Platform integrations toggleable
- Performance settings adjustable
- UI themes customizable

### Extension Limits

**Chrome Extension Limits**:
- **Content Scripts**: Limited injection points
- **Storage**: 10MB local storage
- **Memory**: Shared with browser
- **CPU**: Background script limits

**Workarounds**:
- Efficient data structures
- Compression for large data
- Background processing for heavy tasks
- User education about limits

## 🧪 Testing Architecture

### Testing Strategy

**Unit Tests**:
- Individual module testing
- Utility function testing
- API wrapper testing
- Error handling testing

**Integration Tests**:
- Module interaction testing
- Message passing testing
- Storage operations testing
- UI component testing

**End-to-End Tests**:
- User workflow testing
- Platform integration testing
- Performance testing
- Cross-browser testing (Chrome variants)

### Test Environment

**Mock Services**:
- Mock chrome.ai API for testing
- Mock storage for data tests
- Mock DOM for UI tests
- Mock network for integration tests

**Test Data**:
- Sample web pages
- Test PDF documents
- Example images
- Audio test files

## 🔄 Deployment Architecture

### Build Process

**Development Build**:
- Unminified source
- Debug logging enabled
- Source maps included
- Development flags active

**Production Build**:
- Minified and optimized
- Debug logging removed
- Performance optimizations
- Security enhancements

### Version Management

**Versioning Strategy**:
- Semantic versioning (MAJOR.MINOR.PATCH)
- Feature flags for gradual rollout
- Backward compatibility where possible
- Deprecation warnings for old features

**Update Strategy**:
- Automatic updates from Chrome Web Store
- Manual updates for development
- Migration scripts for data format changes
- User notification for breaking changes

## 🎯 Future Architecture Considerations

### Planned Improvements

**Performance**:
- Web Workers for heavy processing
- IndexedDB for larger storage
- WebAssembly for compute-intensive tasks
- Better GPU utilization

**Features**:
- Plugin system for third-party integrations
- Cross-browser compatibility
- Mobile browser support
- Desktop application version

**Architecture**:
- Micro-frontend architecture
- Service worker enhancements
- Better offline support
- Enhanced caching strategies

### Technical Debt

**Areas for Improvement**:
- TypeScript migration for better type safety
- More comprehensive testing
- Better documentation generation
- Enhanced developer tools
- Performance profiling tools

---

*This architecture document provides a high-level overview. For detailed implementation, see individual module documentation and code comments.*