# Quick Start Guide

Get WriteBee up and running in just a few minutes. This guide will walk you through the installation and basic setup.

## 🎯 Prerequisites

Before installing WriteBee, ensure you have:

1. **Google Chrome 138+** (Canary/Dev version recommended)
2. **Sufficient Storage**: 22+ GB free space for Gemini Nano model
3. **System Requirements**:
   - **Windows**: Windows 10/11
   - **macOS**: macOS 13+ (Ventura or later)
   - **Linux**: Modern distribution with Chrome support
   - **ChromeOS**: Chromebook Plus recommended
   - **RAM**: 16+ GB recommended
   - **GPU**: 4+ GB VRAM recommended for better performance

## 📥 Installation Steps

### Step 1: Enable Chrome AI Features

1. Open Chrome and navigate to `chrome://flags`
2. Search for and enable these flags:
   - `#optimization-guide-on-device-model` → Set to **"Enabled BypassPerfRequirement"**
   - `#prompt-api-for-gemini-nano` → Set to **"Enabled"**
   - `#on-device-model-download` → Set to **"Enabled"** (if available)
3. **Restart Chrome** completely

### Step 2: Load WriteBee Extension

1. **Download WriteBee**:
   ```bash
   git clone https://github.com/yourusername/writebee.git
   cd writebee
   ```
   Or download the ZIP from GitHub and extract it.

2. **Load in Chrome**:
   - Open `chrome://extensions/`
   - Enable **Developer mode** (toggle in top right)
   - Click **"Load unpacked"**
   - Select the `WriteBee` folder you downloaded/extracted

3. **Verify Installation**:
   - You should see WriteBee in your extensions list
   - The WriteBee icon (🐝) should appear in your Chrome toolbar

### Step 3: Initialize AI Model

1. **First-time Setup**:
   - Click the WriteBee icon in your toolbar
   - The side panel will open
   - WriteBee will automatically start downloading the Gemini Nano model

2. **Monitor Download**:
   - Open `chrome://on-device-internals` in a new tab
   - Go to the **"On-Device Model"** section
   - You'll see download progress for "Gemini Nano"
   - **Note**: This may take 10-30 minutes depending on your internet speed

3. **Verify Model Status**:
   - Once downloaded, you'll see "Model downloaded" status
   - In WriteBee side panel, you should see "AI Ready" status

## 🎮 First-Time Usage

### Basic Text Processing

1. **Select Text**:
   - Navigate to any webpage with text content
   - Select some text (highlight with your mouse)

2. **Use Floating Toolbar**:
   - A yellow floating toolbar will appear near your selection
   - Try these actions:
     - **Summarize**: Get a concise summary
     - **Translate**: Translate to another language
     - **Rewrite**: Improve writing style
     - **Explain**: Get explanations of complex concepts

3. **View Results**:
   - Results appear in the WriteBee side panel
   - You can copy, save, or regenerate results

### Side Panel Chat

1. **Open Side Panel**:
   - Click the WriteBee icon in Chrome toolbar
   - Or use keyboard shortcut: `Ctrl+Shift+Y` (Windows/Linux) or `Cmd+Shift+Y` (Mac)

2. **Start Chatting**:
   - Type your question in the chat input
   - Press Enter or click Send
   - Try asking: "What can you do?"

3. **Explore Features**:
   - Click the **"Chat with this page"** button to ask about current webpage
   - Click the **PDF icon** to upload and chat with PDFs
   - Click the **Library icon** to access prompt templates

## ⚙️ Initial Configuration

### Language Settings

1. **Set Default Language**:
   - Open WriteBee side panel
   - Click the **Settings icon** (gear)
   - Select your preferred output language
   - Choose translation preferences

2. **Customize Output**:
   - Configure summary length (Short/Medium/Long)
   - Set writing style (Professional/Casual/Formal)
   - Choose output format (Markdown/Plain text)

### Platform Integrations

WriteBee automatically detects and integrates with these platforms:

- **Gmail**: AI email composer appears in compose window
- **Outlook**: AI assistant in new email window
- **YouTube**: Video summary panel appears automatically
- **LinkedIn**: Post and comment assistance
- **Twitter/X**: Tweet composition and thread analysis
- **GitHub**: Repository summaries

No additional setup needed - just visit these sites and WriteBee will activate.

## 🚨 Troubleshooting First Launch

### Common Issues

**Issue**: "AI Model not available" error
**Solution**:
1. Verify Chrome version is 138+
2. Check that AI flags are enabled
3. Monitor download at `chrome://on-device-internals`
4. Wait for complete download (22GB)

**Issue**: Floating toolbar not appearing
**Solution**:
1. Refresh the webpage
2. Ensure text selection is not too small
3. Check if page has restrictive content policies
4. Try on a different website

**Issue**: Side panel not opening
**Solution**:
1. Click WriteBee icon in toolbar
2. Check if extension is enabled in `chrome://extensions`
3. Try keyboard shortcut `Ctrl+Shift+Y`

**Issue**: Slow performance
**Solution**:
1. Close unnecessary tabs
2. Ensure sufficient RAM available
3. Model runs faster after initial warm-up
4. Consider using Chrome Canary for latest optimizations

## 📱 Mobile Support

WriteBee currently works on:
- **Chrome for Desktop** (Windows, macOS, Linux, ChromeOS)
- **ChromeOS devices** (Chromebook Plus recommended)

**Not yet supported**:
- Chrome for Android/iOS
- Other browsers (Firefox, Safari, Edge)

## 🔄 Updating WriteBee

### Manual Update
1. Pull latest changes:
   ```bash
   cd writebee
   git pull origin main
   ```
2. Reload extension in `chrome://extensions`
3. Click the refresh icon on WriteBee card

### Automatic Updates
When available on Chrome Web Store:
- Updates will install automatically
- No action required from user

## 🎉 Next Steps

Now that you have WriteBee installed, explore these features:

1. **Try the Prompt Library** - Access pre-built templates
2. **Upload a PDF** - Chat with your documents
3. **Visit YouTube** - Get video summaries
4. **Compose an email in Gmail** - Use AI email assistant
5. **Select images** - Try OCR and image description

For detailed instructions on all features, see the [Complete User Guide](user-guide.md).

---

**Need Help?** Check the [Troubleshooting Guide](troubleshooting.md) or open an issue on GitHub.