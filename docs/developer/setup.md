# Development Setup Guide

This guide will help you set up a development environment for WriteBee, allowing you to contribute to the project or customize it for your needs.

## 🛠️ Prerequisites

### System Requirements
- **Operating System**: Windows 10/11, macOS 13+, Linux, or ChromeOS
- **Google Chrome**: Version 138+ (Chrome Canary/Dev recommended)
- **Node.js**: Version 18+ (for development tools)
- **Git**: For version control
- **Text Editor/IDE**: VS Code, WebStorm, or any modern code editor

### Chrome AI Requirements
- Chrome AI flags enabled (see Quick Start guide)
- 22+ GB free storage for Gemini Nano model
- 16+ GB RAM recommended for development

## 📦 Project Structure

```
WriteBee/
├── manifest.json          # Extension manifest (Manifest V3)
├── background.js         # Service worker (background script)
├── content.js           # Main content script
├── side_panel.html      # Side panel interface
├── side_panel.js        # Side panel logic
├── styles.css           # Global styles
├── modules/             # Feature modules
│   ├── ai.js           # Core AI service
│   ├── ragEngine.js    # RAG implementation
│   ├── multimodal.js   # Image/audio processing
│   ├── pdf.js          # PDF processing
│   ├── gmail.js        # Gmail integration
│   ├── youtube.js      # YouTube integration
│   └── ...             # Other modules
├── libs/               # Third-party libraries
├── icons/              # Extension icons
├── imagenes/           # Documentation images
└── docs/              # Documentation
```

## 🚀 Setup Instructions

### Step 1: Clone the Repository

```bash
# Clone the repository
git clone https://github.com/yourusername/writebee.git
cd writebee

# Install development dependencies (if any)
npm install  # or yarn install
```

### Step 2: Enable Chrome Developer Mode

1. Open Chrome and navigate to `chrome://extensions/`
2. Enable **Developer mode** (toggle in top right)
3. Click **"Load unpacked"**
4. Select the `WriteBee` folder

### Step 3: Enable Chrome AI Features

For development, you need additional flags:

```bash
# On macOS/Linux, you can set flags via command line
# Note: This requires Chrome to be closed first

# macOS
/Applications/Google\ Chrome\ Canary.app/Contents/MacOS/Google\ Chrome\ Canary \
  --enable-features=OptimizationGuideOnDeviceModel,PromptApiForGeminiNano \
  --enable-blink-features=DocumentPolicy

# Windows (Command Prompt)
"C:\Program Files\Google\Chrome Canary\Application\chrome.exe" ^
  --enable-features=OptimizationGuideOnDeviceModel,PromptApiForGeminiNano ^
  --enable-blink-features=DocumentPolicy

# Or manually in chrome://flags:
# - #optimization-guide-on-device-model → "Enabled BypassPerfRequirement"
# - #prompt-api-for-gemini-nano → "Enabled"
# - #enable-experimental-web-platform-features → "Enabled"
```

### Step 4: Development Workflow

#### Hot Reload Setup
Chrome extensions don't support true hot reload, but you can:

1. **Auto-reload extension** (recommended for development):
   ```javascript
   // Add to background.js for development
   if (chrome.runtime && chrome.runtime.reload) {
     chrome.runtime.reload();
   }
   ```

2. **Use Chrome's extension reload**:
   - Go to `chrome://extensions/`
   - Find WriteBee
   - Click the refresh icon after making changes

3. **Development script** (package.json):
   ```json
   {
     "scripts": {
       "dev": "nodemon --watch '**/*.js' --watch '**/*.html' --watch '**/*.css' --exec 'echo Reload extension manually'",
       "build": "echo Build process here"
     }
   }
   ```

#### Debugging Tools

**Content Scripts**:
1. Open DevTools on any webpage
2. Go to Sources → Content scripts
3. Find WriteBee scripts

**Background Script**:
1. Go to `chrome://extensions/`
2. Find WriteBee
3. Click "service worker" link

**Side Panel**:
1. Open WriteBee side panel
2. Right-click → Inspect

**Console Logs**:
- Background: `chrome://extensions/` → Inspect view service worker
- Content scripts: Webpage DevTools console
- Side panel: Side panel DevTools console

## 🔧 Development Configuration

### Environment Variables

Create a `.env` file for development:

```env
# Development flags
DEBUG=true
LOG_LEVEL=debug
ENABLE_EXPERIMENTAL_FEATURES=true

# API endpoints (if using external services in development)
YOUTRANSCRIPTS_API=https://www.youtranscripts.com/api

# Feature toggles
ENABLE_RAG=true
ENABLE_MULTIMODAL=true
ENABLE_PDF=true
```

### Local Storage for Development

WriteBee uses `chrome.storage.local`. For development, you might want to:

1. **Clear storage frequently**:
   ```javascript
   // In DevTools console
   chrome.storage.local.clear(() => {
     console.log('Storage cleared');
   });
   ```

2. **Mock data for testing**:
   ```javascript
   // Create a development helper
   const devHelper = {
     loadMockData: async () => {
       await chrome.storage.local.set({
         chatHistory: [...],
         settings: {...},
         prompts: [...]
       });
     }
   };
   ```

## 🧪 Testing

### Manual Testing Checklist

1. **Core Features**:
   - [ ] Text selection → floating toolbar
   - [ ] Side panel opens/closes
   - [ ] AI responses work
   - [ ] Chat history persists

2. **Platform Integrations**:
   - [ ] Gmail compose integration
   - [ ] YouTube video summaries
   - [ ] LinkedIn post assistance
   - [ ] Twitter thread analysis

3. **Advanced Features**:
   - [ ] PDF upload and chat
   - [ ] Image OCR and description
   - [ ] Audio recording/transcription
   - [ ] RAG engine (web page chat)

4. **Error Handling**:
   - [ ] Network errors
   - [ ] Permission denials
   - [ ] Large file handling
   - [ ] Memory limits

### Automated Testing Setup

While WriteBee doesn't have full test automation yet, you can set up:

```bash
# Install testing dependencies
npm install --save-dev jest @types/jest puppeteer

# Basic test structure
mkdir tests
```

Example test (`tests/ai-service.test.js`):
```javascript
describe('AI Service', () => {
  test('summarize function exists', () => {
    expect(typeof aiService.summarize).toBe('function');
  });

  test('translate returns promise', async () => {
    const result = await aiService.translate('Hello', 'es');
    expect(typeof result).toBe('string');
  });
});
```

## 🐛 Debugging Common Issues

### Issue: "chrome.ai is undefined"
**Solution**:
1. Verify Chrome version is 138+
2. Check AI flags are enabled
3. Restart Chrome completely
4. Check `chrome://on-device-internals` for model status

### Issue: Content scripts not loading
**Solution**:
1. Check manifest.json matches
2. Verify page URL matches content_scripts.matches
3. Check for CSP restrictions on target site
4. Reload extension

### Issue: Side panel not communicating
**Solution**:
1. Check service worker is running
2. Verify message passing setup
3. Check for errors in DevTools console
4. Ensure side_panel.html loads correctly

### Issue: Storage not persisting
**Solution**:
1. Check storage permissions in manifest
2. Verify storage API calls
3. Check for quota exceeded errors
4. Clear and retry

## 📝 Code Style Guidelines

### JavaScript
- Use ES6+ features
- Async/await preferred over callbacks
- JSDoc comments for public functions
- Consistent error handling

```javascript
/**
 * Summarizes text using AI
 * @param {string} text - Text to summarize
 * @param {Object} options - Summary options
 * @returns {Promise<string>} Summary result
 */
async function summarizeText(text, options = {}) {
  try {
    const result = await aiService.summarize(text, options);
    return result;
  } catch (error) {
    console.error('Summarization failed:', error);
    throw new Error(`Failed to summarize: ${error.message}`);
  }
}
```

### CSS
- BEM naming convention
- CSS variables for theming
- Mobile-first responsive design

```css
/* BEM example */
.writebee-toolbar {
  /* Component */
}

.writebee-toolbar--visible {
  /* Modifier */
}

.writebee-toolbar__button {
  /* Element */
}
```

### HTML
- Semantic HTML5
- ARIA attributes for accessibility
- Data attributes for JavaScript hooks

## 🔄 Build Process

While WriteBee doesn't require complex builds, you can set up:

```json
{
  "scripts": {
    "lint": "eslint .",
    "format": "prettier --write '**/*.{js,html,css,json}'",
    "pack": "zip -r writebee.zip . -x '*.git*' 'node_modules/*' '*.md'",
    "validate": "web-ext lint"
  }
}
```

## 🚀 Deployment

### For Testing
1. Load unpacked extension in Chrome
2. Test on target platforms
3. Fix issues
4. Repeat

### For Distribution
1. Update version in manifest.json
2. Run validation: `npm run validate`
3. Create ZIP: `npm run pack`
4. Submit to Chrome Web Store (when ready)

## 📚 Additional Resources

- [Chrome Extension Documentation](https://developer.chrome.com/docs/extensions/)
- [Manifest V3 Migration Guide](https://developer.chrome.com/docs/extensions/migrating/to-service-workers/)
- [Chrome AI API Documentation](https://developer.chrome.com/docs/ai/)
- [Web Extensions API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions)

## 🤝 Contributing

See the [Contributing Guide](contributing.md) for details on:
- Code submission process
- Pull request guidelines
- Issue reporting
- Feature requests

---

**Development Tips**:
- Use Chrome Canary for latest features
- Keep extension reloaded during development
- Monitor console logs in all contexts
- Test on multiple platforms

Happy coding! 🚀