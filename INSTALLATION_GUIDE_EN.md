# WriteBee Installation Guide

## Quick Installation

### Step 1: Enable Chrome AI Features

1. Open Chrome and navigate to `chrome://flags`
2. Search for and enable the following flags:
   - `#optimization-guide-on-device-model` → Set to **"Enabled BypassPerfRequirement"**
   - `#prompt-api-for-gemini-nano` → Set to **"Enabled"**
3. **Restart Chrome** to apply changes

### Step 2: Load the Extension

1. Download or clone the WriteBee repository
2. Open Chrome and go to `chrome://extensions/`
3. Enable **Developer mode** (toggle in top right corner)
4. Click **"Load unpacked"** button
5. Select the WriteBee folder containing the extension files

### Step 3: Initialize AI Model

1. After loading the extension, Chrome will automatically download the Gemini Nano AI model
2. Monitor download progress at `chrome://on-device-internals`
3. Wait for completion (may take 10-30 minutes depending on internet speed)
4. Once ready, you'll see "Model downloaded" status

### Step 4: Start Using WriteBee

1. **Select text** on any webpage to see the floating toolbar
2. **Click the WriteBee icon** in Chrome toolbar to open side panel
3. **Right-click images** for AI-powered image actions
4. **Use context menu** for additional AI features

---

## System Requirements

### Minimum Requirements
- **Chrome Version**: 138+ (Canary/Dev recommended)
- **Operating System**: Windows 10/11, macOS 13+, Linux, ChromeOS (Chromebook Plus)
- **Storage**: 22+ GB free space (for Gemini Nano model)
- **RAM**: 8+ GB recommended
- **Internet**: Unlimited/unmetered connection for initial download

### Recommended Requirements
- **Chrome Version**: Latest Canary/Dev build
- **Storage**: 50+ GB free space
- **RAM**: 16+ GB
- **GPU**: 4+ GB VRAM (for better performance)
- **CPU**: 4+ cores

---

## Troubleshooting

### Common Issues & Solutions

#### Issue 1: AI Features Not Working
**Symptoms**: Summarize/Translate buttons don't work, no AI responses
**Solutions**:
1. Verify Chrome version is 138+
2. Check that AI flags are properly enabled
3. Monitor model download at `chrome://on-device-internals`
4. Restart Chrome and reload extension

#### Issue 2: Model Download Stuck
**Symptoms**: Download progress stuck at 0% or very slow
**Solutions**:
1. Ensure stable internet connection
2. Check available disk space (need 22+ GB)
3. Try restarting Chrome
4. Check `chrome://on-device-internals` for error messages

#### Issue 3: Extension Not Loading
**Symptoms**: Extension doesn't appear in Chrome toolbar
**Solutions**:
1. Verify Developer mode is enabled
2. Check for error messages in `chrome://extensions/`
3. Try reloading the extension
4. Check console for errors (F12 → Console)

#### Issue 4: Permission Errors
**Symptoms**: "Permission denied" for microphone or other features
**Solutions**:
1. Click extension icon → Manage extension → Site access
2. Set to "On all sites" or "On specific sites"
3. Grant microphone permission when prompted
4. Check Chrome settings for site permissions

#### Issue 5: Performance Issues
**Symptoms**: Slow responses, high CPU usage
**Solutions**:
1. Close unnecessary tabs
2. Restart Chrome
3. Check available RAM
4. Disable other AI extensions temporarily

---

## Advanced Configuration

### Customizing AI Settings

#### Language Preferences
1. Open WriteBee side panel
2. Click settings icon (gear)
3. Set default language for translations
4. Configure output preferences

#### Prompt Library
1. Access prompt library from side panel
2. Create custom prompts
3. Organize by category
4. Set default templates

#### Privacy Settings
1. All data is processed locally by default
2. No configuration needed for privacy
3. Chat history stored locally only
4. Can clear history from settings

### Developer Options

#### Debug Mode
1. Open Chrome DevTools (F12)
2. Go to Console tab
3. Filter for "WriteBee" logs
4. Enable verbose logging in extension settings

#### Testing Features
1. Test on different websites
2. Verify platform integrations
3. Check multimodal features
4. Test with various file types

#### Performance Monitoring
1. Monitor CPU/RAM usage
2. Check network requests (should be minimal)
3. Test with large documents
4. Verify offline functionality

---

## Updating WriteBee

### Manual Update
1. Pull latest changes from repository
2. Go to `chrome://extensions/`
3. Click refresh icon on WriteBee extension
4. Extension will reload with updates

### Automatic Updates
When loading from a Git repository:
- Chrome may automatically detect changes
- Manual refresh may still be required
- Check for update notifications

### Version Compatibility
- Always check Chrome version requirements
- Verify AI API compatibility
- Test after major Chrome updates
- Report issues on GitHub

---

## Uninstallation

### Remove Extension
1. Go to `chrome://extensions/`
2. Find WriteBee extension
3. Click "Remove"
4. Confirm removal

### Clean Up Data
1. Extension removal automatically clears:
   - Local storage data
   - Chat history
   - Settings
2. AI model remains in Chrome (can be manually removed)
3. To remove AI model: Clear browser data → Advanced → "On-device AI models"

---

## Support & Resources

### Getting Help
- **GitHub Issues**: Report bugs or request features
- **Documentation**: Read full documentation in README_EN.md
- **Community**: Check for user forums or discussions

### Useful Links
- `chrome://on-device-internals` - AI model status
- `chrome://extensions/` - Extension management
- `chrome://flags` - Feature flags
- GitHub repository - Source code and issues

### Tips for Best Experience
1. Use Chrome Canary/Dev for latest AI features
2. Keep Chrome updated
3. Monitor disk space for AI models
4. Test on supported platforms first
5. Report any issues for faster fixes

---

## Privacy Notice

### Data Processing
- ✅ **All processing local** - No data sent to cloud
- ✅ **No API keys** - Uses Chrome's built-in AI
- ✅ **Local storage only** - Chat history stays on device
- ✅ **No tracking** - No analytics or telemetry

### Permissions Explained
- **ActiveTab**: To inject AI tools into web pages
- **Storage**: To save chat history and settings locally
- **Scripting**: To modify page content for AI features
- **Offscreen**: For background processing tasks
- **Microphone**: For voice input features (optional)

### Security Features
- Sandboxed execution environment
- Minimal required permissions
- No external network requests for AI processing
- Regular security updates through Chrome

---

**Need more help?** Check our full documentation or create an issue on GitHub!