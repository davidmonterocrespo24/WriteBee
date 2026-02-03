# Contributing Guide

Thank you for your interest in contributing to WriteBee! This guide will help you understand the contribution process, coding standards, and best practices for the project.

## 🤝 How to Contribute

### Ways to Contribute

1. **Report Bugs** - File issues for bugs you encounter
2. **Suggest Features** - Propose new features or improvements
3. **Submit Code** - Fix bugs or implement features
4. **Improve Documentation** - Help improve docs and examples
5. **Answer Questions** - Help other users in discussions
6. **Share Ideas** - Participate in design discussions

### Contribution Workflow

1. **Fork the Repository**
   ```bash
   # Fork on GitHub, then clone your fork
   git clone https://github.com/YOUR-USERNAME/writebee.git
   cd writebee
   ```

2. **Create a Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/issue-description
   ```

3. **Make Your Changes**
   - Follow coding standards
   - Add tests if applicable
   - Update documentation

4. **Test Your Changes**
   ```bash
   # Load extension in Chrome
   # Test on multiple platforms
   # Verify no regressions
   ```

5. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "feat: add new feature description"
   # Use conventional commit messages
   ```

6. **Push to Your Fork**
   ```bash
   git push origin feature/your-feature-name
   ```

7. **Create Pull Request**
   - Go to the original repository on GitHub
   - Click "New Pull Request"
   - Select your branch
   - Fill out the PR template
   - Submit for review

## 📋 Pull Request Guidelines

### PR Template

When creating a pull request, please include:

```markdown
## Description
Brief description of the changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update
- [ ] Code refactoring
- [ ] Performance improvement

## Testing
- [ ] Manual testing performed
- [ ] Added/updated tests
- [ ] All tests pass
- [ ] Tested on multiple platforms

## Checklist
- [ ] Code follows project style guidelines
- [ ] Documentation updated
- [ ] No new warnings/errors
- [ ] Backward compatible (if applicable)
- [ ] Performance considered
- [ ] Security considerations addressed

## Screenshots (if applicable)
<!-- Add screenshots for UI changes -->

## Related Issues
Fixes #(issue number)

## Additional Notes
Any additional information
```

### PR Review Process

1. **Automated Checks**:
   - Code formatting
   - Linting
   - Basic validation

2. **Maintainer Review**:
   - Code quality
   - Architecture decisions
   - Testing coverage
   - Documentation

3. **Testing**:
   - Manual testing by maintainers
   - Cross-platform verification
   - Performance testing

4. **Approval**:
   - At least one maintainer approval required
   - All checks must pass
   - No breaking changes without discussion

## 🏗️ Project Structure

### Directory Layout

```
writebee/
├── manifest.json          # Extension manifest
├── background.js         # Service worker
├── content.js           # Main content script
├── side_panel.html      # Side panel UI
├── side_panel.js        # Side panel logic
├── styles.css           # Global styles
├── modules/             # Feature modules
│   ├── ai.js           # AI service
│   ├── ragEngine.js    # RAG implementation
│   ├── multimodal.js   # Image/audio processing
│   ├── pdf.js          # PDF processing
│   ├── gmail.js        # Gmail integration
│   ├── youtube.js      # YouTube integration
│   └── ...             # Other modules
├── libs/               # Third-party libraries
├── icons/              # Extension icons
├── imagenes/           # Documentation images
├── docs/              # Documentation
│   ├── user/          # User documentation
│   ├── developer/     # Developer documentation
│   └── technical/     # Technical documentation
└── tests/             # Test files (planned)
```

### Module Organization

Each module should:
- Have a single responsibility
- Export a clear API
- Include JSDoc documentation
- Handle errors gracefully
- Be testable in isolation

## 💻 Coding Standards

### JavaScript Standards

#### General Guidelines

```javascript
// Use ES6+ features
const example = () => {
  // Arrow functions for callbacks
  return Promise.resolve();
};

// Async/await preferred over callbacks
async function fetchData() {
  try {
    const data = await apiCall();
    return processData(data);
  } catch (error) {
    handleError(error);
    throw error;
  }
}

// Use template literals
const message = `Hello, ${name}!`;

// Destructuring
const { prop1, prop2 } = object;
const [first, second] = array;
```

#### Naming Conventions

```javascript
// Variables and functions - camelCase
const userName = 'John';
function calculateTotal() {}

// Classes - PascalCase
class UserManager {}

// Constants - UPPER_SNAKE_CASE
const MAX_RETRIES = 3;
const DEFAULT_SETTINGS = {};

// Private members - _prefix
class Example {
  #privateField; // ES2022 private field
  _protectedMethod() {} // Conventionally protected
}

// Event handlers - onEventName
function onClickHandler() {}
function onTextSelected() {}
```

#### Error Handling

```javascript
// Use custom error classes
class WriteBeeError extends Error {
  constructor(message, code, details = {}) {
    super(message);
    this.name = 'WriteBeeError';
    this.code = code;
    this.details = details;
  }
}

// Throw meaningful errors
if (!text) {
  throw new WriteBeeError(
    'Text is required',
    'INVALID_INPUT',
    { field: 'text' }
  );
}

// Async error handling
async function process() {
  try {
    const result = await operation();
    return result;
  } catch (error) {
    if (error instanceof WriteBeeError) {
      // Handle known errors
      logError(error);
      throw error;
    } else {
      // Wrap unknown errors
      throw new WriteBeeError(
        'Operation failed',
        'UNKNOWN_ERROR',
        { originalError: error }
      );
    }
  }
}
```

### CSS Standards

#### BEM Methodology

```css
/* Block */
.writebee-toolbar {
  /* Component styles */
}

/* Element */
.writebee-toolbar__button {
  /* Child element */
}

.writebee-toolbar__button--primary {
  /* Modifier */
}

.writebee-toolbar__button--disabled {
  /* State modifier */
}
```

#### CSS Variables

```css
:root {
  /* Color palette */
  --color-primary: #ffd700;
  --color-secondary: #333333;
  --color-background: #ffffff;
  --color-text: #333333;
  
  /* Spacing */
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  
  /* Typography */
  --font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-size-sm: 12px;
  --font-size-md: 14px;
  --font-size-lg: 16px;
  
  /* Animation */
  --transition-fast: 150ms;
  --transition-normal: 300ms;
  --transition-slow: 500ms;
}

/* Usage */
.element {
  color: var(--color-primary);
  padding: var(--spacing-md);
  font-family: var(--font-family);
  transition: all var(--transition-normal) ease;
}
```

### HTML Standards

```html
<!-- Semantic HTML5 -->
<section class="writebee-chat">
  <header class="writebee-chat__header">
    <h2 class="writebee-chat__title">Chat</h2>
  </header>
  
  <div class="writebee-chat__messages" role="log">
    <!-- Messages -->
  </div>
  
  <footer class="writebee-chat__footer">
    <form class="writebee-chat__form">
      <label for="message-input" class="visually-hidden">
        Type your message
      </label>
      <textarea 
        id="message-input"
        class="writebee-chat__input"
        placeholder="Type your message..."
        aria-label="Chat message input"
      ></textarea>
      <button 
        type="submit"
        class="writebee-chat__submit"
        aria-label="Send message"
      >
        Send
      </button>
    </form>
  </footer>
</section>
```

## 📝 Documentation Standards

### JSDoc Documentation

```javascript
/**
 * Summarizes text using AI
 * 
 * @param {string} text - The text to summarize
 * @param {Object} [options] - Summary options
 * @param {string} [options.language='en'] - Output language
 * @param {string} [options.style='concise'] - Summary style
 * @param {number} [options.maxLength=500] - Maximum length
 * @returns {Promise<string>} The summarized text
 * @throws {WriteBeeError} If text is empty or AI unavailable
 * @example
 * const summary = await summarize('Long text...', {
 *   language: 'es',
 *   style: 'detailed'
 * });
 */
async function summarize(text, options = {}) {
  // Implementation
}
```

### README Files

Each directory should have a README.md explaining:
- Purpose of the directory
- Key files and their roles
- How to use the code
- Dependencies
- Examples

### Code Comments

```javascript
// Good comments explain WHY, not WHAT

// Bad: Obvious comment
let x = 5; // Set x to 5

// Good: Explains reasoning
// Using exponential backoff to avoid overwhelming the API
// with retries during temporary outages
const delay = Math.pow(2, attempt) * 1000;

// Good: Explains complex logic
// The RAG engine uses TF-IDF for vectorization because:
// 1. It's lightweight and works client-side
// 2. No external dependencies needed
// 3. Provides good enough accuracy for our use case
const vectors = calculateTFIDF(documents);
```

## 🧪 Testing Standards

### Test Structure

```javascript
// tests/ai-service.test.js
describe('AI Service', () => {
  let aiService;
  
  beforeEach(() => {
    // Setup
    aiService = new AIService();
  });
  
  afterEach(() => {
    // Cleanup
    aiService.cleanup();
  });
  
  describe('summarize()', () => {
    test('summarizes text correctly', async () => {
      const text = 'Long text to summarize...';
      const result = await aiService.summarize(text);
      
      expect(result).toBeDefined();
      expect(typeof result).toBe('string');
      expect(result.length).toBeLessThan(text.length);
    });
    
    test('handles empty text', async () => {
      await expect(aiService.summarize('')).rejects.toThrow(
        WriteBeeError
      );
    });
    
    test('respects maxLength option', async () => {
      const text = 'A'.repeat(1000);
      const result = await aiService.summarize(text, {
        maxLength: 100
      });
      
      expect(result.length).toBeLessThanOrEqual(100);
    });
  });
  
  describe('translate()', () => {
    // Translation tests
  });
});
```

### Test Categories

1. **Unit Tests**: Test individual functions/modules
2. **Integration Tests**: Test module interactions
3. **E2E Tests**: Test complete user flows
4. **Performance Tests**: Test speed and memory usage
5. **Cross-browser Tests**: Test on different Chrome versions

### Mocking Guidelines

```javascript
// Mock Chrome APIs
const mockChrome = {
  storage: {
    local: {
      set: jest.fn(),
      get: jest.fn(),
      remove: jest.fn()
    }
  },
  runtime: {
    sendMessage: jest.fn()
  }
};

global.chrome = mockChrome;

// Mock external services
jest.mock('../modules/ai.js', () => ({
  summarize: jest.fn().mockResolvedValue('Mock summary'),
  translate: jest.fn().mockResolvedValue('Mock translation')
}));

// Mock time
jest.useFakeTimers();
```

## 🔍 Code Review Checklist

### Before Submitting

- [ ] Code follows style guidelines
- [ ] No console.log statements in production code
- [ ] Error handling implemented
- [ ] Documentation updated
- [ ] Tests added/updated
- [ ] No security vulnerabilities
- [ ] Performance considered
- [ ] Accessibility considered
- [ ] Internationalization considered
- [ ] Backward compatibility maintained

### During Review

1. **Code Quality**:
   - Is the code clean and readable?
   - Are there any code smells?
   - Is the architecture appropriate?

2. **Functionality**:
   - Does it work as intended?
   - Are edge cases handled?
   - Is it efficient?

3. **Testing**:
   - Are tests comprehensive?
   - Do tests pass?
   - Are there any gaps?

4. **Documentation**:
   - Is the code well-documented?
   - Are APIs documented?
   - Are examples provided?

5. **Security**:
   - Any security concerns?
   - Input validation?
   - Data sanitization?

## 🚀 Development Setup

### Quick Start

```bash
# Clone and setup
git clone https://github.com/yourusername/writebee.git
cd writebee

# Install dependencies (if any)
npm install

# Load in Chrome
# 1. Open chrome://extensions/
# 2. Enable Developer mode
# 3. Click "Load unpacked"
# 4. Select writebee folder

# Enable AI features
# 1. Open chrome://flags/
# 2. Enable #optimization-guide-on-device-model
# 3. Enable #prompt-api-for-gemini-nano
# 4. Restart Chrome
```

### Development Scripts

```json
{
  "scripts": {
    "lint": "eslint .",
    "format": "prettier --write '**/*.{js,html,css,json}'",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "build": "node build.js",
    "pack": "zip -r writebee.zip . -x '*.git*' 'node_modules/*' '*.md'",
    "validate": "web-ext lint"
  }
}
```

## 🐛 Bug Reports

### Creating Bug Reports

When reporting bugs, please include:

```markdown
## Bug Description
Clear description of the bug

## Steps to Reproduce
1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Screenshots/Recordings
If applicable

## Environment
- WriteBee Version: [e.g., 1.2.0]
- Chrome Version: [e.g., 138.0.7111.0]
- Operating System: [e.g., Windows 11, macOS 14]
- AI Model Status: [e.g., Downloaded, Downloading, Unavailable]

## Console Logs
Relevant console output

## Additional Context
Any other information
```

### Bug Triage Process

1. **New Issue**: Labeled and assigned priority
2. **Reproduction**: Maintainers attempt to reproduce
3. **Investigation**: Root cause analysis
4. **Fix Development**: Bug fix implementation
5. **Testing**: Verification of fix
6. **Release**: Included in next release

## 🎯 Feature Requests

### Submitting Feature Requests

```markdown
## Problem Statement
What problem does this solve?

## Proposed Solution
How should it work?

## Alternatives Considered
Other approaches considered

## Use Cases
Who will use this and how?

## Implementation Details
Technical considerations

## Mockups/Screenshots
If applicable

## Priority
High/Medium/Low
```

### Feature Evaluation Criteria

1. **Alignment**: Does it align with project goals?
2. **Value**: How much value does it provide?
3. **Complexity**: How complex is implementation?
4. **Maintenance**: Long-term maintenance burden?
5. **Adoption**: Will users actually use it?

## 📦 Release Process

### Versioning

WriteBee uses [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

### Release Checklist

- [ ] All tests pass
- [ ] Documentation updated
- [ ] Changelog updated
- [ ] Version bumped in manifest.json
- [ ] Code reviewed
- [ ] Performance tested
- [ ] Cross-platform tested
- [ ] Security audit completed

### Changelog Format

```markdown
## [1.2.0] - 2024-01-15

### Added
- New feature description
- Another new feature

### Changed
- Improved performance of X
- Updated dependency Y

### Fixed
- Bug fix description
- Another bug fix

### Deprecated
- Feature being deprecated

### Removed
- Feature removed

### Security
- Security fix
```

## 🏆 Recognition

Contributors are recognized in:

1. **README.md**: List of contributors
2. **Release Notes**: Credit for significant contributions
3. **GitHub Contributors**: Automatic recognition
4. **Documentation**: Credit for documentation improvements

## ❓ Getting Help

### Resources

- **Documentation**: `/docs/` directory
- **Issues**: GitHub issue tracker
- **Discussions**: GitHub discussions (if enabled)
- **Code**: Source code with inline documentation

### Communication Guidelines

1. **Be respectful**: Treat everyone with respect
2. **Be constructive**: Focus on solutions, not problems
3. **Be patient**: Maintainers are volunteers
4. **Be clear**: Provide clear, detailed information
5. **Be inclusive**: Welcome diverse perspectives

## 📄 License

By contributing to WriteBee, you agree that your contributions will be licensed under the project's [MIT License](LICENSE).

---

Thank you for contributing to WriteBee! Your efforts help make this project better for everyone. 🚀