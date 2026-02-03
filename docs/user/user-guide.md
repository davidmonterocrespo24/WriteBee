# Complete User Guide

This comprehensive guide covers all features and capabilities of WriteBee. Learn how to make the most of your AI assistant.

## 📋 Table of Contents

1. [Text Selection & Processing](#-text-selection--processing)
2. [Side Panel Chat](#-side-panel-chat)
3. [Chat with Web Pages](#-chat-with-web-pages)
4. [PDF Processing](#-pdf-processing)
5. [YouTube Integration](#-youtube-integration)
6. [Image Actions](#-image-actions)
7. [Audio & Voice](#-audio--voice)
8. [Prompt Library](#-prompt-library)
9. [Grammar Checker](#-grammar-checker)
10. [Settings & Customization](#-settings--customization)

## ✏️ Text Selection & Processing

WriteBee's core feature is intelligent text processing. Here's how to use it:

### Basic Text Actions

1. **Select Text**:
   - Highlight any text on any webpage
   - Floating toolbar appears automatically
   - Available actions depend on context

2. **Available Actions**:

| Action | Description | Best For |
|--------|-------------|----------|
| **Summarize** | Creates concise summary | Articles, reports, long text |
| **Translate** | Translates to target language | Multilingual content |
| **Rewrite** | Improves clarity and style | Emails, documents, posts |
| **Explain** | Explains complex concepts | Technical content, jargon |
| **Expand** | Adds details and examples | Brief notes, outlines |
| **Simplify** | Makes text easier to understand | Complex explanations |
| **Grammar Check** | Corrects grammar and spelling | Any writing with errors |

3. **Using the Floating Toolbar**:
   - **Position**: Appears near selected text
   - **Actions**: Click any button to process
   - **Results**: Appear in side panel
   - **Multiple selections**: Process different texts sequentially

### Advanced Text Features

**Hierarchical Summarization**:
- For text > 4000 characters
- Automatically chunks and summarizes in parts
- Combines results for comprehensive summary
- Preserves key information across sections

**Context-Aware Translation**:
- Detects source language automatically
- Preserves formatting and structure
- Maintains technical terms when appropriate
- Multiple language options available

**Style Customization**:
- **Professional**: Business documents, emails
- **Casual**: Social media, personal messages
- **Formal**: Academic papers, official documents
- **Creative**: Stories, marketing content

## 💬 Side Panel Chat

The side panel is your main interface for extended conversations and complex tasks.

### Opening the Side Panel

**Multiple Ways to Open**:
1. Click WriteBee icon in Chrome toolbar
2. Keyboard shortcut: `Ctrl+Shift+Y` (Win/Linux) or `Cmd+Shift+Y` (Mac)
3. Click "Open Chat" from floating toolbar
4. Right-click page → "Open WriteBee Chat"

### Chat Interface Components

```
┌─────────────────────────────────────┐
│  🐝 WriteBee Assistant              │
├─────────────────────────────────────┤
│                                     │
│  [Chat History]                     │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ [Message Input Area]        │   │
│  └─────────────────────────────┘   │
│  [Quick Action Buttons]             │
│  [Attachment Options]               │
└─────────────────────────────────────┘
```

### Quick Action Buttons

**Top Row (Always Visible)**:
- **Chat with this page**: Ask questions about current webpage
- **Summarize page**: Get page summary
- **Upload PDF**: Process PDF documents
- **Clear chat**: Start new conversation

**Bottom Row (Contextual)**:
- **Prompt Library**: Access templates
- **Voice Input**: Record audio
- **Settings**: Configure options
- **Help**: Open documentation

### Chat Features

**Conversation Memory**:
- Maintains context across messages
- Remembers previous questions and answers
- Can reference earlier parts of conversation
- Clear with "New Chat" button

**Streaming Responses**:
- Responses appear word-by-word
- Can interrupt generation
- Faster than waiting for complete response
- Visual typing indicator

**Markdown Support**:
- **Headers**: `# Heading`, `## Subheading`
- **Lists**: `- Item`, `1. Numbered`
- **Code**: ```javascript code blocks```
- **Links**: `[text](url)`
- **Bold/Italic**: `**bold**`, `*italic*`

**Copy & Save Options**:
- **Copy**: Copy entire response to clipboard
- **Copy Code**: Extract just code blocks
- **Save as Note**: Save to local storage
- **Export**: Export conversation as text file

## 🌐 Chat with Web Pages

Ask questions about any webpage using WriteBee's RAG engine.

### How It Works

1. **Indexing**:
   - WriteBee extracts page content
   - Splits into manageable chunks
   - Creates searchable index
   - Processes linked pages (optional)

2. **Question Answering**:
   - You ask a question
   - System finds relevant content
   - Combines context with question
   - Generates accurate answer

### Usage Examples

**Basic Questions**:
- "What is this article about?"
- "Who are the main characters?"
- "What are the key findings?"

**Research Questions**:
- "Find statistics about climate change"
- "Compare different approaches"
- "What evidence supports this claim?"

**Analysis Questions**:
- "What's the author's main argument?"
- "Are there any biases in this article?"
- "How reliable are the sources?"

### Advanced Features

**Link Analysis**:
- Automatically indexes relevant linked pages
- Considers multiple sources for answers
- Provides source citations
- Can follow specific links on request

**Multi-language Support**:
- Works with pages in 6+ languages
- Questions can be in different language than page
- Automatic language detection
- Cross-language retrieval

**Context Building**:
- Smart chunking (300 words with overlap)
- Preserves paragraph boundaries
- Maintains document structure
- Handles tables and lists

## 📄 PDF Processing

Upload and interact with PDF documents using WriteBee's advanced PDF engine.

### Supported PDF Types

**Text-based PDFs** (Best Results):
- Digital documents (Word exports, reports)
- Academic papers
- eBooks
- Manuals and guides

**Scanned PDFs** (Good Results):
- Scanned documents (OCR required)
- Image-based PDFs
- Photocopies
- Historical documents

**Complex Layouts** (Variable Results):
- Magazines with columns
- Forms and applications
- Technical drawings
- Mixed media documents

### Uploading PDFs

**Methods**:
1. **Side Panel**: Click PDF icon → Select file
2. **Drag & Drop**: Drag PDF into side panel
3. **Context Menu**: Right-click PDF file → "Open with WriteBee"

**Processing Steps**:
1. **Upload**: File transferred to browser
2. **Extraction**: Multiple methods attempted:
   - PDF.js (primary)
   - Regex patterns (secondary)
   - FileReader (fallback)
3. **Indexing**: Text chunked and indexed
4. **Ready**: Chat interface appears

### PDF Chat Features

**Ask About Content**:
- "Summarize this document"
- "What are the main points?"
- "Find information about [topic]"
- "Extract key statistics"

**Document Analysis**:
- "How many pages?"
- "What's the document structure?"
- "List all headings"
- "Find references"

**Specific Queries**:
- "What does page 15 say about..."
- "Find the conclusion section"
- "Extract all formulas"
- "List authors and affiliations"

### PDF Actions

**Summarization**:
- Full document summary
- Chapter-by-chapter summaries
- Executive summary
- Key points extraction

**Translation**:
- Translate entire document
- Translate specific sections
- Maintain formatting
- Preserve technical terms

**Extraction**:
- Extract tables as markdown
- Pull quotes and citations
- Get bibliography
- Extract contact information

## 🎬 YouTube Integration

Get instant summaries of YouTube videos with captions.

### Automatic Detection

WriteBee automatically detects YouTube videos when:
- Video has captions (auto-generated or manual)
- Video is playing or loaded
- Page is youtube.com/watch?v=...

### Using Video Summaries

**Access Methods**:
1. **Automatic**: Summary panel appears below video
2. **Manual**: Click "Video Summary" in floating toolbar
3. **Side Panel**: Click "Summarize this video" in chat

**Summary Types**:

**Hierarchical Summary** (Long Videos):
- Breaks video into segments
- Summarizes each segment
- Combines for overall summary
- Includes timestamps

**Key Points** (All Videos):
- Bulleted list of main ideas
- Concise and scannable
- Highlights important moments
- Mentions key speakers/topics

**TL;DR** (Quick Overview):
- One-paragraph summary
- Main takeaway
- Ideal for sharing
- Quick understanding

### Features

**Progress Tracking**:
- Shows summarization progress
- Real-time updates
- Cancel anytime
- Resume if interrupted

**Regeneration**:
- Generate different summary styles
- Adjust length (short/medium/long)
- Focus on specific aspects
- Try alternative approaches

**Copy Options**:
- Copy full summary
- Copy key points only
- Copy with timestamps
- Copy as markdown

### Requirements

**Must Have**:
- YouTube video with captions
- Chrome 138+
- WriteBee extension loaded
- Internet connection (for transcript)

**Nice to Have**:
- Signed in to YouTube (for some videos)
- Good internet speed (for faster processing)
- Video not age-restricted or private

## 🖼️ Image Actions

Process images with AI-powered vision capabilities.

### Image Detection

WriteBee detects images that are:
- **Size**: >200px in either dimension
- **Type**: `<img>` tags, background images, canvas
- **Source**: Local or remote URLs
- **Format**: JPEG, PNG, GIF, WebP, SVG

### Accessing Image Actions

**Method 1: Floating Action Button**:
- Hover over medium/large images
- Yellow WriteBee button appears top-right
- Click for action menu

**Method 2: Context Menu**:
- Right-click any image
- Select "WriteBee Actions"
- Choose from available options

**Method 3: Side Panel**:
- Drag & drop image into chat
- Or click attachment icon
- Select image file

### Available Actions

**Extract Text (OCR)**:
- Pulls text from images
- Handles screenshots, photos, documents
- Preserves formatting when possible
- Multiple language support

**Describe Image**:
- Generates alt text description
- Detailed visual analysis
- Identifies objects, people, scenes
- Provides context and meaning

**Explain Image**:
- For complex images (diagrams, charts)
- Explains relationships and concepts
- Interprets data visualizations
- Provides educational context

**Translate Text in Image**:
- Extracts text first
- Translates to target language
- Maintains image context
- Useful for foreign language images

### Use Cases

**Productivity**:
- Extract text from screenshots
- Read text in photos
- Process document images
- Capture information from graphics

**Accessibility**:
- Generate alt text for images
- Describe visual content
- Make images accessible
- Understand complex visuals

**Research**:
- Analyze charts and graphs
- Extract data from images
- Understand diagrams
- Process scientific visuals

**Creative**:
- Get inspiration from images
- Analyze composition
- Understand artistic elements
- Generate descriptions for content

## 🎙️ Audio & Voice

Use voice input and process audio content.

### Voice Input

**Setting Up Microphone**:
1. Click microphone icon in side panel
2. Grant microphone permission
3. Start speaking
4. Click stop when finished

**Features**:
- Real-time transcription
- Multiple language support
- Punctuation auto-insertion
- Edit transcribed text
- Send as chat message

**Best Practices**:
- Speak clearly and at moderate pace
- Use in quiet environment
- Keep messages concise
- Edit transcription if needed

### Audio Processing

**Supported Formats**:
- WebM (Chrome default)
- MP3 (via conversion)
- WAV (limited support)
- OGG (limited support)

**Audio Actions**:
- **Transcribe**: Speech to text
- **Summarize**: Audio content summary
- **Translate**: Transcribe and translate
- **Analyze**: Extract key information

### Use Cases

**Note Taking**:
- Dictate notes while browsing
- Capture ideas quickly
- Hands-free operation
- Multi-tasking support

**Accessibility**:
- Voice commands for navigation
- Audio descriptions
- Voice-controlled features
- Hands-free browsing

**Productivity**:
- Dictate emails and messages
- Voice search and commands
- Audio note capture
- Meeting note transcription

## 📚 Prompt Library

Access and manage AI prompt templates.

### Accessing the Library

**Methods**:
1. **Side Panel**: Click library icon (book) in input area
2. **Keyboard**: `Ctrl+P` (Win/Linux) or `Cmd+P` (Mac)
3. **Menu**: Three dots → "Prompt Library"

### Library Interface

**Categories**:
- **Text**: Summarize, Translate, Explain, Expand, Simplify
- **Writing**: Professional, Casual, Email, Social Media
- **Formatting**: Lists, Tables, Code, Structured
- **Custom**: Your saved prompts

**Search**:
- Type to filter prompts
- Search by name or keywords
- Real-time results
- Clear search with X

### Using Prompts

**Insert Prompt**:
1. Find prompt in library
2. Click to insert into chat
3. Fill in variables (if any)
4. Send or modify

**Template Variables**:
- `{text}`: Selected or input text
- `{language}`: Target language
- `{style}`: Writing style
- `{length}`: Output length
- `{format}`: Output format

**Example Prompts**:

**Professional Email**:
```
Write a professional email about: {text}
Style: {style}
Length: {length}
```

**Code Explanation**:
```
Explain this code: {text}
Assume audience: Beginner/Intermediate/Expert
Include examples: Yes/No
```

**Research Summary**:
```
Summarize this research: {text}
Include: Key findings, Methodology, Limitations
Format: Bullet points
```

### Custom Prompts

**Creating Prompts**:
1. Click "+ Add Custom Prompt"
2. Enter name and description
3. Write template with variables
4. Save for future use

**Editing Prompts**:
- Click edit icon on saved prompt
- Modify name, description, or template
- Save changes
- Cancel to discard

**Deleting Prompts**:
- Click trash icon
- Confirm deletion
- Cannot undo deletion
- System prompts cannot be deleted

**Import/Export**:
- Export prompts as JSON
- Import from JSON file
- Share with others
- Backup your collection

## ✍️ Grammar Checker

Advanced grammar and spelling correction powered by Chrome's Proofreader API.

### Accessing Grammar Check

**Methods**:
1. **Text Selection**: Select text → "Grammar Check"
2. **Real-time**: Type in text fields → automatic checking
3. **Side Panel**: Paste text → "Check Grammar"

### Features

**Error Detection**:
- **Spelling**: Misspelled words
- **Punctuation**: Missing or incorrect punctuation
- **Capitalization**: Incorrect case usage
- **Grammar**: Sentence structure issues
- **Style**: Word choice improvements

**Visual Indicators**:
- **Red wavy underline**: Spelling errors
- **Blue wavy underline**: Grammar errors
- **Green wavy underline**: Style suggestions
- **Click to view**: Suggestions popup

### Using Grammar Check

**For Selected Text**:
1. Select text with errors
2. Click "Grammar Check" in toolbar
3. View results in side panel:
   - Error count and types
   - Corrected version
   - List of changes
   - "Replace All" button

**Real-time Checking**:
1. Type in any text field
2. Errors highlighted automatically
3. Click underlined text
4. Choose suggestion or dismiss

**Replace All Feature**:
- One-click correction of all errors
- Works in textareas and inputs
- Copies corrected text to clipboard
- Shows confirmation message

### Error Types

**Common Errors Detected**:
- **Their/There/They're** confusion
- **Your/You're** mistakes
- **Its/It's** errors
- **Then/Than** confusion
- **Affect/Effect** misuse
- **Comma splices**
- **Run-on sentences**
- **Fragment sentences**
- **Subject-verb agreement**
- **Pronoun agreement**

**Advanced Detection**:
- **Passive voice** (suggests active)
- **Wordy phrases** (suggests concise)
- **Jargon** (suggests plain language)
- **Redundancies** (removes repetition)
- **Clichés** (suggests original phrasing)

### Limitations

**Currently Supports**:
- English language only
- Chrome 141+ required
- Active Origin Trial for Proofreader API
- Text in editable fields and selections

**Not Yet Supported**:
- Other languages
- Offline checking
- Custom dictionaries
- Style guide preferences

## ⚙️ Settings & Customization

Configure WriteBee to match your preferences.

### Accessing Settings

**Methods**:
1. **Side Panel**: Click gear icon
2. **Extension Popup**: Right-click icon → Options
3. **Keyboard**: `Ctrl+,` (Win/Linux) or `Cmd+,` (Mac)

### General Settings

**Language Preferences**:
- **Default Output Language**: Set preferred language
- **Translation Language**: Default target for translations
- **Auto-detect Source**: Detect source language automatically
- **Language Pairs**: Save frequently used translations

**Output Customization**:
- **Summary Length**: Short/Medium/Long
- **Writing Style**: Professional/Casual/Formal/Creative
- **Output Format**: Markdown/Plain text/HTML
- **Code Highlighting**: Enable/disable syntax highlighting

**Interface Settings**:
- **Theme**: Light/Dark/Auto
- **Font Size**: Small/Medium/Large
- **Animation Speed**: Fast/Normal/Slow
- **Toolbar Delay**: How quickly toolbar appears

### Feature Settings

**Text Processing**:
- **Auto-summarize**: For very long selections
- **Smart Translation**: Context-aware translation
- **Expand Threshold**: When to use expand vs rewrite
- **Explanation Depth**: Simple/Detailed explanations

**Chat Features**:
- **Conversation Memory**: Enable/disable context
- **Streaming Responses**: Word-by-word or full response
- **Auto-scroll**: Scroll to new messages
- **Message Timestamps**: Show/hide time

**Platform Integrations**:
- **Enable/disable per platform**:
  - Gmail AI Composer
  - Outlook Assistant
  - YouTube Summaries
  - LinkedIn Tools
  - Twitter Features
  - GitHub Analysis
- **Custom triggers**: When to activate
- **Button placement**: Where to show buttons

### Privacy Settings

**Data Handling**:
- **Local Processing**: All AI runs on your device
- **No Data Sent**: Nothing leaves your computer
- **Storage**: Chat history stored locally
- **Clear Data**: Option to delete all local data

**Permissions**:
- **Microphone**: For voice input
- **File Access**: For PDF uploads
- **Page Content**: For web page chat
- **Storage**: For settings and history

**Transparency**:
- **Model Information**: Which AI model is used
- **Processing Location**: Confirmation of local processing
- **Data Usage**: What data is stored locally
- **Clear Indicators**: Show when AI is processing

### Advanced Settings

**Performance**:
- **Cache Size**: How much to cache
- **Parallel Processing**: Number of simultaneous tasks
- **Memory Usage**: Limit RAM usage
- **GPU Acceleration**: Enable/disable GPU usage

**Developer Options**:
- **Debug Mode**: Show technical information
- **Logging**: Enable/disable console logs
- **API Endpoints**: Custom endpoints (advanced)
- **Experimental Features**: Try new features early

**Keyboard Shortcuts**:
- **Open Side Panel**: Customize shortcut
- **Quick Actions**: Assign shortcuts to common actions
- **Navigation**: Chat navigation shortcuts
- **Text Selection**: Selection-based shortcuts

### Resetting Settings

**Options**:
- **Reset to Defaults**: All settings
- **Reset Section**: Specific category
- **Export Settings**: Backup to file
- **Import Settings**: Restore from backup

**Warning**: Resetting cannot be undone. Export settings first if important.

## 🎯 Tips & Best Practices

### General Tips

1. **Start Simple**: Try basic text selection first
2. **Use Shortcuts**: Learn keyboard shortcuts for speed
3. **Experiment**: Try different actions on same text
4. **Combine Features**: Use multiple features together

### Performance Tips

1. **Close Unused Tabs**: Free up memory for AI
2. **Restart Chrome**: If performance degrades
3. **Check Model Status**: Ensure AI model is loaded
4. **Update Regularly**: Get latest optimizations

### Productivity Tips

1. **Create Custom Prompts**: For repetitive tasks
2. **Use Voice Input**: When typing is inconvenient
3. **Save Frequently Used**: Bookmark common operations
4. **Combine with Other Tools**: Use WriteBee as part of workflow

### Troubleshooting Tips

1. **Refresh Page**: If features not working
2. **Check Permissions**: Ensure required permissions granted
3. **Update Chrome**: Use latest version
4. **Check Console**: For error messages (F12)

## 🔄 Updates & Maintenance

### Checking for Updates

**Manual Check**:
1. Go to `chrome://extensions`
2. Find WriteBee
3. Check version number
4. Compare with GitHub releases

**Automatic Updates**:
- When on Chrome Web Store
- Updates install automatically
- No user action required
- Notifications for major updates

### Backup Your Data

**What to Backup**:
- Custom prompts
- Chat history (if enabled)
- Settings preferences
- Saved notes and exports

**Backup Methods**:
1. **Export Settings**: From settings menu
2. **Manual Backup**: Copy WriteBee folder
3. **Sync**: If using Chrome sync (future)
4. **Cloud Backup**: Manual upload of exports

### Reporting Issues

**When to Report**:
- Features not working
- Error messages
- Performance problems
- Missing functionality

**How to Report**:
1. **GitHub Issues**: Best for technical issues
2. **Feedback Form**: In extension (if available)
3. **Email**: For sensitive issues
4. **Community**: For questions and help

**Information to Include**:
- Chrome version
- WriteBee version
- Steps to reproduce
- Error messages
- Screenshots if helpful

---

*This guide covers all current features. For the latest updates, check the [GitHub repository](https://github.com/yourusername/writebee).*