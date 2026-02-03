# WriteBee User Manual

## Table of Contents

1. [Getting Started](#getting-started)
2. [Basic Features](#basic-features)
3. [Advanced Features](#advanced-features)
4. [Platform Integrations](#platform-integrations)
5. [Troubleshooting](#troubleshooting)
6. [FAQ](#faq)

## Getting Started

### Installation

#### Step 1: Download and Enable
1. **Clone or download** the WriteBee extension files
2. **Open Chrome** and go to `chrome://extensions/`
3. **Enable Developer mode** (toggle in top right)
4. **Click "Load unpacked"** and select the WriteBee folder

#### Step 2: Enable Chrome AI Features
1. Navigate to `chrome://flags/#optimization-guide-on-device-model`
2. Set to **Enabled BypassPerfRequirement**
3. Navigate to `chrome://flags/#prompt-api-for-gemini-nano`
4. Set to **Enabled**
5. **Restart Chrome**

#### Step 3: Initialize AI Model
1. **First use** will trigger model download
2. Monitor progress at `chrome://on-device-internals`
3. Wait for "Model downloaded" status (10-30 minutes)
4. **Ready to use!**

### First Time Setup

#### Side Panel Access
- Click the **WriteBee icon** in Chrome toolbar
- Or use keyboard shortcut: `Ctrl+Shift+Y` (Windows/Linux) or `Cmd+Shift+Y` (Mac)

#### Permissions
WriteBee may request:
- **Microphone access** for voice input
- **Page content access** for text processing
- **Storage permission** for saving preferences

## Basic Features

### Text Selection & Processing

#### How to Use:
1. **Select any text** on a webpage
2. **Floating toolbar appears** automatically
3. **Choose an action** from available options

#### Available Actions:

| Action | Description | Best For |
|--------|-------------|----------|
| **Summarize** | Create concise summary | Articles, long posts |
| **Translate** | Translate to any language | Foreign language content |
| **Rewrite** | Improve writing style | Emails, documents |
| **Explain** | Simplify complex concepts | Technical content |
| **Grammar Check** | Fix errors & improve writing | Any text with errors |
| **Expand** | Add details and examples | Brief notes, outlines |
| **Generate** | Create new content | Empty text fields |

#### Example Workflow:
1. Select a paragraph from a news article
2. Click **Summarize** in floating toolbar
3. View summary in side panel
4. Click **Copy** to clipboard
5. Paste where needed

### Side Panel Chat

#### Accessing Chat:
1. Click **WriteBee icon** in toolbar
2. Side panel opens with chat interface
3. Type your question or request

#### Chat Features:
- **Conversation history** - Previous chats saved
- **Context awareness** - Remembers conversation
- **Quick actions** - Buttons for common tasks
- **Markdown support** - Beautiful formatting

#### Chat Examples:
```
You: Summarize this article about climate change
WriteBee: [Provides concise summary]

You: Can you make it shorter?
WriteBee: [Provides TL;DR version]

You: Translate to Spanish
WriteBee: [Provides Spanish translation]
```

### Prompt Library

#### Accessing Library:
1. Open side panel
2. Click **library icon** (📚) in input area
3. Browse or search prompts

#### Using Pre-built Prompts:
1. **Browse categories**: Text, Writing, Formatting
2. **Click a prompt** to insert
3. **Add your text** if needed
4. **Send** to execute

#### Creating Custom Prompts:
1. Click **"+ Add Custom Prompt"**
2. Enter **Name** and **Description**
3. Write **Prompt Template**
4. Use **variables** like `{text}`, `{language}`
5. Click **Save**

#### Example Custom Prompt:
```
Name: Professional Email
Description: Convert casual text to professional email
Template: Convert the following text into a professional business email:
{text}

Use formal tone and include proper email structure.
```

## Advanced Features

### Grammar Checker

#### Basic Usage:
1. Select text with potential errors
2. Click **Grammar Check** in toolbar
3. View corrections in side panel

#### Features:
- **Error Types Detected**:
  - Spelling mistakes
  - Grammar errors
  - Punctuation issues
  - Capitalization errors
  - Missing words

- **Correction Options**:
  - **View All Errors**: Complete list with explanations
  - **Corrected Text**: Fully corrected version
  - **Replace All**: One-click fix for selected text
  - **Copy Corrected**: Copy to clipboard

#### Real-time Checking:
- **Type in any text field**
- **Errors highlighted** with colored underlines
- **Click underlined text** for suggestions
- **Apply fixes** individually

#### Statistics:
- Total errors found
- Error type breakdown
- Success rate tracking

### Image Processing

#### Accessing Image Actions:

**Method 1: Hover Actions**
1. Hover over **medium/large images** (>200px)
2. **WriteBee button** appears (top-right)
3. Click for available actions

**Method 2: Context Menu**
1. **Right-click** any image
2. Select **WriteBee** from menu
3. Choose action

#### Available Image Actions:

| Action | Description | Example Use |
|--------|-------------|-------------|
| **Extract Text** | OCR from images | Screenshots, photos with text |
| **Describe Image** | Generate description | Social media alt text |
| **Explain Image** | Detailed analysis | Diagrams, infographics |
| **Summarize Image** | Key points extraction | Complex visuals |

#### Example Workflow:
1. Find image with text (screenshot, document photo)
2. Right-click → **WriteBee** → **Extract Text**
3. Text appears in side panel
4. Use other actions on extracted text

### Audio Processing

#### Voice Input:
1. Click **microphone icon** in side panel
2. **Allow microphone access** when prompted
3. **Speak your prompt**
4. Transcription appears automatically
5. Click **Send** or edit as needed

#### Audio File Processing:
1. Open side panel
2. Click **upload button** (📎)
3. Select **audio file** (MP3, WAV, WebM)
4. Wait for transcription
5. Use transcribed text

#### Supported Formats:
- WebM (Chrome recording)
- MP3
- WAV
- OGG

### PDF Processing

#### Uploading PDFs:
1. Open side panel
2. Click **PDF upload button** (📄)
3. Select PDF file
4. Wait for processing (progress shown)

#### PDF Features:
- **Text Extraction**: Extract all text content
- **Chat with PDF**: Ask questions about content
- **Summarization**: Generate PDF summary
- **Key Points**: Extract main ideas

#### Example PDF Chat:
```
You: What are the main findings in this research paper?
WriteBee: [Based on PDF content] The main findings are...

You: Can you summarize the methodology section?
WriteBee: [Provides methodology summary]
```

#### Supported PDF Types:
- Text-based PDFs
- Scanned PDFs (via OCR)
- Password-protected (if unlocked)
- Multi-page documents

### YouTube Integration

#### Automatic Detection:
1. Open **YouTube video** with captions
2. **Summary panel** appears automatically
3. Click **"Video Summary"** button

#### Features:
- **Automatic Transcript** extraction
- **Hierarchical Summarization** for long videos
- **Key Points** with timestamps
- **Progress Tracking** during processing

#### Example Usage:
1. Watch educational video
2. Get instant summary
3. Copy key points for notes
4. Use in research or study

#### Requirements:
- Video must have captions (auto-generated OK)
- Chrome 138+ with AI features enabled
- Stable internet connection for transcript fetch

## Platform Integrations

### Gmail Integration

#### Accessing AI Composer:
1. Open **Gmail**
2. Click **"Compose"** new email
3. Look for **"AI WriteBee"** button in toolbar
4. Click to open composer

#### Email Templates:
1. **15+ Professional Templates**:
   - Business Email
   - Follow-up
   - Thank You
   - Introduction
   - Meeting Request
   - And more...

2. **Using Templates**:
   - Select template from dropdown
   - View template tips
   - Enter brief description
   - Customize options

#### Customization Options:
- **Length**: Short, Medium, Long, Auto
- **Formality**: Informal, Neutral, Formal, Auto
- **Format**: Email, Message, Comment
- **Tone**: Professional, Enthusiastic, Humorous
- **Language**: 6 supported languages

#### Workflow:
1. Open AI Composer
2. Select template
3. Describe email purpose
4. Adjust options (optional)
5. Generate email
6. Choose: Insert, Copy, or Regenerate

### Outlook Integration

#### Similar to Gmail:
1. Open **Outlook**
2. Click **"New email"**
3. Find **"AI WriteBee"** button
4. Same features as Gmail

#### Differences:
- Different UI integration points
- Same template library
- Same customization options

### LinkedIn Integration

#### Available Features:
1. **Post Creation**:
   - Professional tone
   - Industry-specific language
   - Hashtag suggestions

2. **Comment Assistance**:
   - Thoughtful responses
   - Professional tone
   - Engagement optimization

3. **Message Drafting**:
   - Connection requests
   - Follow-up messages
   - Professional correspondence

#### Usage:
1. Navigate to LinkedIn
2. WriteBee detects platform
3. Contextual suggestions appear
4. Use AI assistance as needed

### Twitter/X Integration

#### Features:
- **Tweet Composition**: Engaging tweets
- **Thread Summarization**: Long thread analysis
- **Reply Suggestions**: Smart responses
- **Engagement Tips**: Improve reach

#### Usage:
1. Open Twitter/X
2. Compose tweet or view thread
3. Use WriteBee for assistance
4. Apply suggestions

### GitHub Integration

#### Features:
- **Repository Summary**: Quick overview
- **Code Explanation**: Understand code snippets
- **Issue Analysis**: Summarize issues/PRs
- **Documentation Help**: Improve docs

#### Usage:
1. Browse GitHub repository
2. Use WriteBee for summaries
3. Understand complex code
4. Improve documentation

### Google Search Integration

#### Features:
- **Search Result Summaries**: Quick overviews
- **Page Analysis**: Deep content understanding
- **Research Compilation**: Multiple sources
- **Comparison**: Different viewpoints

#### Usage:
1. Perform Google search
2. Use WriteBee on results
3. Get summarized information
4. Compare sources

## Customization & Settings

### Language Preferences

#### Setting Default Language:
1. Open side panel
2. Click **settings icon** (⚙️)
3. Select **Language Preferences**
4. Choose default languages for:
   - Translations
   - Output
   - Interface

#### Supported Languages:
- **Full Support**: English, Spanish, French, German, Italian, Portuguese
- **Translation**: 100+ languages via Chrome API
- **Interface**: Follows Chrome language

### Output Formatting

#### Customizing Output:
1. Access settings
2. Select **Output Preferences**
3. Choose:
   - **Format**: Markdown, Plain text, HTML
   - **Length**: Short, Medium, Long defaults
   - **Tone**: Professional, Casual, Formal defaults

#### Markdown Features:
- **Headings** with proper hierarchy
- **Lists** (bulleted and numbered)
- **Code blocks** with syntax highlighting
- **Tables** for structured data
- **Links** with proper formatting

### Privacy Settings

#### Data Management:
1. **Local Processing**: All AI on your device
2. **No Cloud Storage**: Nothing sent to servers
3. **Clear History**: Option to delete conversations
4. **Export Data**: Backup your prompts and settings

#### Controlling Access:
- **Microphone**: Enable/disable voice input
- **Page Access**: Control which sites WriteBee works on
- **Storage**: Manage local storage usage

## Troubleshooting

### Common Issues & Solutions

#### Issue: AI Model Not Loading
**Symptoms:**
- "Model not available" errors
- AI features don't work
- Side panel shows loading forever

**Solutions:**
1. Check Chrome version (must be 138+)
2. Verify AI flags are enabled:
   - `chrome://flags/#optimization-guide-on-device-model`
   - `chrome://flags/#prompt-api-for-gemini-nano`
3. Check model status at `chrome://on-device-internals`
4. Restart Chrome
5. Reinstall extension

#### Issue: Extension Not Injecting
**Symptoms:**
- No floating toolbar
- Platform integrations missing
- Side panel works but page features don't

**Solutions:**
1. Check extension is enabled (`chrome://extensions/`)
2. Verify site permissions (click extension icon → site access)
3. Clear browser cache
4. Disable conflicting extensions
5. Reload the page

#### Issue: Grammar Check Not Working
**Symptoms:**
- No error highlighting
- "Grammar check unavailable" message
- Real-time checking not working

**Solutions:**
1. Check Chrome version (141+ required for Proofreader API)
2. Verify Origin Trial status
3. Check language (English only currently)
4. Ensure text selection is in supported element

#### Issue: Performance Problems
**Symptoms:**
- Slow responses
- High memory usage
- Extension crashes

**Solutions:**
1. Close unused tabs
2. Clear WriteBee cache (settings → clear data)
3. Reduce chunk sizes for large documents
4. Update Chrome to latest version
5. Check available system memory

### Error Messages

#### Common Errors:

| Error Message | Cause | Solution |
|--------------|-------|----------|
| "AI model not initialized" | Model download incomplete | Wait for download, check `chrome://on-device-internals` |
| "Permission denied" | Missing extension permission | Grant permission when prompted |
| "Network error" | Internet connection issue | Check connection, retry |
| "Content too large" | Document exceeds limits | Process in smaller sections |
| "Unsupported format" | File type not supported | Use supported formats (PDF, images, audio) |

#### Getting Help:
1. Check **Error Details** in side panel
2. Look for **error codes** in console
3. Search **GitHub issues**
4. Contact **support** (if available)

## FAQ

### General Questions

#### Q: Is WriteBee free to use?
**A:** Yes, WriteBee is completely free and open source. All processing happens on your device.

#### Q: Does WriteBee send my data to the cloud?
**A:** No. All AI processing happens locally on your device using Chrome's built-in AI APIs. Your data never leaves your computer.

#### Q: What are the system requirements?
**A:**
- Chrome 138+ (Canary/Dev recommended)
- 22+ GB free storage (for AI model)
- 4+ GB VRAM (GPU) or 16+ GB RAM (CPU)
- Windows 10/11, macOS 13+, Linux, or ChromeOS

#### Q: How do I update WriteBee?
**A:** Since you loaded it unpacked, update by:
1. Pull latest changes from GitHub
2. Go to `chrome://extensions/`
3. Click **Update** button for WriteBee
4. Reload extension

### Feature Questions

#### Q: Can I use WriteBee offline?
**A:** Yes, after the initial AI model download, all features work offline. The model is stored locally on your device.

#### Q: What languages does WriteBee support?
**A:**
- **Full AI support**: English, Spanish, French, German, Italian, Portuguese
- **Translation**: 100+ languages via Chrome Translator
- **Interface**: Follows your Chrome language

#### Q: Can I customize the AI's writing style?
**A:** Yes! You can control:
- **Length**: Short, Medium, Long
- **Tone**: Professional, Casual, Formal, Creative
- **Format**: Email, Message, Comment, etc.
- **Language**: Output language

#### Q: How accurate is the grammar checker?
**A:** Very accurate for English text. It uses Chrome's Proofreader API which is trained on vast amounts of text. Accuracy may vary for complex grammatical structures.

### Technical Questions

#### Q: Why does the AI model take so long to download?
**A:** The Gemini Nano model is about 2GB in size. Download time depends on your internet speed. Once downloaded, it stays on your device.

#### Q: Can I use WriteBee on mobile Chrome?
**A:** Currently, WriteBee is designed for desktop Chrome. Mobile Chrome doesn't support the required AI APIs yet.

#### Q: How do I backup my prompts and settings?
**A:** Your data is stored locally in Chrome's storage. To backup:
1. Use Chrome's sync feature (if enabled)
2. Export prompts from prompt library
3. Manual backup of Chrome profile

#### Q: Is WriteBee compatible with other AI extensions?
**A:** Generally yes, but conflicts can occur. If you experience issues, try disabling other AI extensions temporarily.

### Privacy & Security

#### Q: What permissions does WriteBee need?
**A:**
- **activeTab**: To access current page content
- **storage**: To save preferences and history
- **contextMenus**: For right-click actions
- **sidePanel**: For chat interface
- **offscreen**: For background processing
- Optional: **microphone** for voice input

#### Q: Can I see what data WriteBee stores?
**A:** Yes, all data is stored locally. You can:
1. Use Chrome DevTools → Application → Storage
2. Check WriteBee's storage usage
3. Clear data anytime from settings

#### Q: Does WriteBee track my browsing?
**A:** No. WriteBee only processes content on pages where you actively use it. It doesn't track browsing history or collect analytics.

### Support & Community

#### Q: Where can I report bugs?
**A:** On the GitHub repository's Issues page. Include:
- Chrome version
- WriteBee version
- Steps to reproduce
- Error messages
- Screenshots if helpful

#### Q: Can I contribute to WriteBee?
**A:** Yes! WriteBee is open source. You can:
- Report bugs
- Suggest features
- Submit code improvements
- Improve documentation

#### Q: Where can I learn more about the technology?
**A:** Check:
- [Chrome AI API documentation](https://developer.chrome.com/docs/ai/)
- [WriteBee GitHub repository](https://github.com/yourusername/writebee)
- [Manifest V3 documentation](https://developer.chrome.com/docs/extensions/mv3/)

## Tips & Tricks

### Productivity Tips

1. **Keyboard Shortcuts**:
   - `Ctrl+Shift+Y`: Open/close side panel
   - `Esc`: Close floating toolbar
   - `Enter`: Send chat message

2. **Quick Actions**:
   - Double-click extension icon for quick chat
   - Middle-click text selection for instant summarize
   - Drag and drop files into side panel

3. **Workflow Optimization**:
   - Create custom prompts for repetitive tasks
   - Use voice input for hands-free operation
   - Save common translations as prompts

### Advanced Usage

1. **Batch Processing**:
   - Process multiple text selections
   - Chain actions (summarize → translate)
   - Combine results from different sources

2. **Research Assistant**:
   - Summarize multiple articles
   - Compare different sources
   - Extract key points across documents

3. **Writing Assistant**:
   - Outline → Expand → Refine workflow
   - Multiple tone options for different audiences
   - Template-based content creation

### Best Practices

1. **For Best Results**:
   - Use clear, specific prompts
   - Provide context when needed
   - Use appropriate length settings
   - Review and edit AI output

2. **Performance**:
   - Close unused tabs during large processing
   - Process long documents in sections
   - Clear history periodically

3. **Privacy**:
   - Review permissions regularly
   - Clear sensitive data after use
   - Use incognito mode for sensitive content

## Glossary

- **AI Model**: The machine learning model that powers WriteBee's features
- **RAG**: Retrieval-Augmented Generation - technology for chatting with documents
- **OCR**: Optical Character Recognition - extracting text from images
- **TF-IDF**: Term Frequency-Inverse Document Frequency - text analysis method
- **Chunking**: Breaking large text into manageable pieces
- **Vectorization**: Converting text to numerical representations for analysis
- **Streaming**: Real-time generation of AI responses
- **Manifest V3**: Latest Chrome extension architecture
- **Service Worker**: Background script that manages extension lifecycle