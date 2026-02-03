# Troubleshooting Guide

This guide helps you resolve common issues with WriteBee. If you don't find your issue here, please check the [GitHub Issues](https://github.com/yourusername/writebee/issues) or open a new one.

## 🚨 Quick Troubleshooting Checklist

Before diving into specific issues, try these general steps:

1. **Refresh the page** (F5 or Ctrl+R)
2. **Restart Chrome** completely
3. **Check Chrome version** (`chrome://version` - must be 138+)
4. **Verify extension is enabled** (`chrome://extensions`)
5. **Check AI model status** (`chrome://on-device-internals`)
6. **Clear browser cache** (if experiencing strange behavior)

## 🔧 Common Issues & Solutions

### Installation Issues

**Issue**: "Extension cannot be loaded" error
**Solution**:
1. Ensure you're using Chrome 138 or higher
2. Check if extension file is corrupted - re-download
3. Verify folder structure is intact
4. Try loading from different directory

**Issue**: Developer mode not working
**Solution**:
1. Go to `chrome://extensions`
2. Toggle Developer mode OFF and ON again
3. Wait a few seconds
4. Try loading again

**Issue**: Extension loads but icon doesn't appear
**Solution**:
1. Click puzzle piece icon in toolbar
2. Pin WriteBee extension
3. If not listed, extension may have failed to load
4. Check console for errors (F12 → Console tab)

### AI Model Issues

**Issue**: "AI Model not available" error
**Causes & Solutions**:

1. **Chrome version too old**:
   ```bash
   # Check version
   chrome://version
   # Must be 138+
   # Update Chrome or use Canary/Dev
   ```

2. **AI flags not enabled**:
   - Go to `chrome://flags`
   - Search for `#optimization-guide-on-device-model`
   - Set to **"Enabled BypassPerfRequirement"**
   - Search for `#prompt-api-for-gemini-nano`
   - Set to **"Enabled"**
   - Restart Chrome

3. **Model not downloaded**:
   - Open `chrome://on-device-internals`
   - Go to "On-Device Model" section
   - Check if Gemini Nano is downloading
   - Wait for completion (10-30 minutes)
   - Requires 22GB free space

4. **Insufficient system requirements**:
   - **Minimum**: 16GB RAM, 4GB VRAM
   - **Recommended**: 32GB RAM, 8GB VRAM
   - Check Task Manager for memory usage
   - Close unnecessary applications

**Issue**: Model downloads but doesn't work
**Solution**:
1. Check model status: Should show "Model downloaded"
2. Try different AI action to trigger initialization
3. Restart Chrome after download completes
4. Check console for specific error messages

**Issue**: Slow AI responses
**Solution**:
1. First request is slow (model loading)
2. Subsequent requests should be faster
3. Check CPU/GPU usage during processing
4. Close other AI-intensive applications
5. Consider using Chrome Canary for latest optimizations

### Floating Toolbar Issues

**Issue**: Toolbar doesn't appear when selecting text
**Causes & Solutions**:

1. **Page restrictions**:
   - Some sites block content scripts
   - Try on different website (like Wikipedia)
   - Check if site uses strict Content Security Policy

2. **Selection too small**:
   - Select at least 10 characters
   - Ensure proper text selection (not images)
   - Try selecting paragraph instead of word

3. **Extension conflict**:
   - Disable other extensions temporarily
   - Test in Chrome guest mode
   - Check for ad blockers interfering

4. **Script loading issue**:
   - Refresh page
   - Check console for errors (F12)
   - Wait for page to fully load

**Issue**: Toolbar appears in wrong position
**Solution**:
1. This is usually a page layout issue
2. Toolbar tries to stay near selection
3. Complex page layouts may cause misplacement
4. Usually still functional despite position

**Issue**: Toolbar actions don't work
**Solution**:
1. Click action, check side panel for errors
2. Ensure side panel is open (click WriteBee icon)
3. Check if AI model is available
4. Try different action to isolate issue

### Side Panel Issues

**Issue**: Side panel won't open
**Causes & Solutions**:

1. **Keyboard shortcut not working**:
   - Default: `Ctrl+Shift+Y` (Win/Linux) or `Cmd+Shift+Y` (Mac)
   - Check if shortcut is being used by another extension
   - Try clicking WriteBee icon in toolbar

2. **Extension icon missing**:
   - Click puzzle piece → pin WriteBee
   - Extension may have crashed
   - Reload extension in `chrome://extensions`

3. **Permission issues**:
   - Ensure sidePanel permission in manifest
   - Check if side panel is enabled in Chrome
   - Try in regular Chrome window (not incognito)

**Issue**: Side panel opens but is blank/empty
**Solution**:
1. Wait a few seconds for loading
2. Refresh side panel (right-click → Reload frame)
3. Check console for loading errors
4. Clear browser cache and try again

**Issue**: Chat history lost
**Solution**:
1. History is stored in Chrome storage
2. Check if storage is corrupted
3. Try clearing and starting fresh
4. Export important conversations regularly

### Platform Integration Issues

**Gmail/Outlook Issues**:

**Issue**: AI button not appearing in compose
**Solution**:
1. Ensure you're on correct domain:
   - Gmail: `mail.google.com`
   - Outlook: `outlook.live.com` or `outlook.office.com`
2. Wait for page to fully load
3. Click compose button to trigger detection
4. Refresh page if still not appearing

**Issue**: Email generation fails
**Solution**:
1. Check internet connection
2. Try shorter description
3. Select different template
4. Check console for specific errors

**Issue**: Can't insert into email
**Solution**:
1. Ensure compose field is editable
2. Try manual paste (Ctrl+V)
3. Check if email is in draft mode
4. Try different browser or clear cache

**YouTube Issues**:

**Issue**: No video summary appears
**Solution**:
1. Video must have captions (auto-generated or manual)
2. Wait for video to load and captions available
3. Check if video is private/age-restricted
4. Try different YouTube video

**Issue**: Summary generation stuck
**Solution**:
1. Very long videos take time
2. Check progress indicator
3. Can cancel and retry
4. Try hierarchical summarization option

**Issue**: Wrong language in summary
**Solution**:
1. Check video language settings
   - Click gear icon → Subtitles/CC
   - Select correct language
2. Set WriteBee language preference
3. Manually specify language in request

**LinkedIn/Twitter Issues**:

**Issue**: Features not loading on social media
**Solution**:
1. These sites frequently update their UI
2. WriteBee may need update for new layout
3. Try classic view if available
4. Report issue on GitHub with screenshot

**Issue**: Post generation quality issues
**Solution**:
1. Be more specific in your request
2. Specify target audience
3. Include key points to cover
4. Adjust tone and length settings

### PDF Processing Issues

**Issue**: Can't upload PDF
**Causes & Solutions**:

1. **File size too large**:
   - Maximum recommended: 50MB
   - Split large PDFs into parts
   - Use compressed versions

2. **File format issues**:
   - Ensure it's a valid PDF file
   - Try re-saving from source
   - Check if PDF is corrupted

3. **Permission issues**:
   - Check file permissions
   - Try different PDF file
   - Ensure not password protected

**Issue**: PDF text extraction fails
**Solution**:
1. Try different extraction method:
   - PDF.js (default)
   - Regex fallback
   - FileReader fallback
2. Scanned PDFs may need OCR
3. Complex layouts may not extract perfectly
4. Try simplifying PDF (print to PDF)

**Issue**: PDF chat not accurate
**Solution**:
1. Check if text extraction was successful
2. Try asking simpler questions first
3. Specify page numbers in questions
4. Use "summarize" to test understanding

### Image Processing Issues

**Issue**: Image actions not available
**Solution**:
1. Image must be >200px in size
2. Wait for image to fully load
3. Hover over image for button to appear
4. Try right-click → WriteBee Actions

**Issue**: OCR fails or inaccurate
**Solution**:
1. Image quality matters
   - Clear, high-contrast images work best
   - Avoid blurry or low-resolution
   - Good lighting conditions
2. Text orientation:
   - Horizontal text works best
   - Angled text may fail
   - Curved text challenging
3. Font issues:
   - Standard fonts work best
   - Decorative fonts may fail
   - Small text may not be recognized

**Issue**: Image description poor quality
**Solution**:
1. Ensure image is appropriate for analysis
2. Complex images may need simpler questions
3. Try "Explain image" instead of "Describe"
4. Provide context in your request

### Audio/Voice Issues

**Issue**: Microphone not working
**Solution**:
1. Check microphone permissions:
   - Click lock icon in address bar
   - Ensure microphone access granted
   - Try in regular window (not incognito)
2. Test microphone in other applications
3. Ensure microphone is not muted
4. Check Chrome audio settings

**Issue**: Voice transcription inaccurate
**Solution**:
1. Speak clearly and at moderate pace
2. Use in quiet environment
3. Check microphone quality
4. Edit transcription manually if needed

**Issue**: Audio processing fails
**Solution**:
1. Check audio format support
2. Keep recordings short (<5 minutes)
3. Ensure good audio quality
4. Try different microphone if available

### Grammar Checker Issues

**Issue**: Grammar check not working
**Requirements**:
- Chrome 141 or higher
- English language text
- Active Origin Trial for Proofreader API
- Text in editable field or selection

**Solution**:
1. Check Chrome version (`chrome://version`)
2. Ensure using English text
3. Check if Proofreader API is available
4. Try different text field

**Issue**: Errors not detected
**Solution**:
1. Grammar checker has limitations
2. May not catch all error types
3. Focus on common errors
4. Use as assistant, not replacement for proofreading

**Issue**: Suggestions not helpful
**Solution**:
1. Grammar is context-dependent
2. Suggestions may not always be perfect
3. Use your judgment
4. Multiple corrections may be needed

### Performance Issues

**Issue**: WriteBee slows down Chrome
**Causes & Solutions**:

1. **Memory usage**:
   - AI model uses significant RAM
   - Close unnecessary tabs
   - Restart Chrome periodically
   - Check Task Manager for memory leaks

2. **CPU usage**:
   - AI processing is CPU-intensive
   - First request after startup is heaviest
   - Subsequent requests should be lighter
   - Consider hardware limitations

3. **Storage issues**:
   - AI model requires 22GB storage
   - Ensure sufficient free space
   - Clear browser cache if needed

**Issue**: Slow response times
**Solution**:
1. Check internet speed (for some features)
2. Close other AI applications
3. Use Chrome Canary for latest optimizations
4. Consider hardware upgrades if consistently slow

### Permission Issues

**Common Permission Problems**:

**Issue**: "Permission denied" errors
**Solution**:
1. Check extension permissions in `chrome://extensions`
2. Ensure all required permissions granted
3. Some sites may block extension access
4. Try in regular window (not incognito)

**Issue**: Can't access page content
**Solution**:
1. Some sites use strict Content Security Policy
2. Try on different website
3. Check if site is in host_permissions
4. May need site-specific workaround

**Issue**: Storage permission issues
**Solution**:
1. Clear Chrome storage if corrupted
2. Check storage quota not exceeded
3. Try resetting extension data
4. Export important data first

## 🔍 Diagnostic Tools

### Chrome Developer Tools

**Accessing Console**:
1. Press F12 or Ctrl+Shift+I
2. Go to Console tab
3. Look for WriteBee-related errors
4. Filter by "WriteBee" or extension ID

**Common Error Messages**:

```
// AI Model errors
"AI Language Model not available"
"Model download failed"
"Insufficient resources"

// Permission errors
"Permission denied"
"Blocked by CSP"
"Invalid host permission"

// API errors
"chrome.ai is undefined"
"LanguageModel not available"
"Proofreader API not available"
```

**Network Tab**:
1. Check for failed requests
2. Look at request/response timing
3. Identify slow resources
4. Check CORS issues

### Chrome Internal Pages

**Useful Diagnostic Pages**:

1. **Extension Management**:
   ```
   chrome://extensions
   ```
   - Check extension status
   - View errors
   - Reload extension

2. **AI Model Status**:
   ```
   chrome://on-device-internals
   ```
   - Model download progress
   - Model availability
   - Resource usage

3. **Flags**:
   ```
   chrome://flags
   ```
   - AI-related flags
   - Experimental features
   - Performance settings

4. **Version Info**:
   ```
   chrome://version
   ```
   - Chrome version
   - Revision numbers
   - Command line flags

5. **Task Manager**:
   ```
   Shift+Esc or chrome://system
   ```
   - Memory usage
   - CPU usage
   - Extension resource usage

### WriteBee Debug Mode

**Enabling Debug Mode**:
1. Open WriteBee side panel
2. Go to Settings → Advanced
3. Enable "Debug Mode"
4. Restart extension

**Debug Information**:
- Console logs with [WriteBee] prefix
- Performance timing
- Error details
- API call logging

## 🛠️ Advanced Troubleshooting

### Resetting WriteBee

**Soft Reset**:
1. Reload extension in `chrome://extensions`
2. Clear WriteBee storage:
   ```javascript
   // In Chrome console on any page
   chrome.storage.local.clear()
   ```
3. Refresh all WriteBee pages

**Hard Reset**:
1. Remove extension completely
2. Delete WriteBee folder
3. Reinstall fresh copy
4. Reconfigure settings

### Testing Individual Features

**Isolation Testing**:
1. Disable all other extensions
2. Use Chrome guest mode
3. Test on simple page (like Wikipedia)
4. Test each feature individually

**Feature Checklist**:
- [ ] Text selection → toolbar appears
- [ ] Click action → side panel shows result
- [ ] Side panel opens via icon
- [ ] Chat works in side panel
- [ ] Platform integrations work
- [ ] PDF upload works
- [ ] Image actions work
- [ ] Voice input works

### System Compatibility

**Minimum System Requirements**:

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Chrome Version** | 138 | 141+ |
| **RAM** | 8GB | 16GB+ |
| **Storage** | 30GB free | 50GB+ free |
| **CPU** | 4 cores | 8+ cores |
| **GPU** | Integrated | 4GB+ VRAM |
| **OS** | Win10/macOS13 | Latest |

**Browser Compatibility**:
- ✅ Chrome 138+
- ✅ Chrome Canary/Dev
- ✅ Chromium builds
- ❌ Firefox (not supported)
- ❌ Safari (not supported)
- ❌ Edge (limited support)

### Network Issues

**Offline Functionality**:
- AI model works offline once downloaded
- Some features require internet:
  - YouTube transcript fetching
  - Some platform integrations
  - Model updates

**Proxy/Network Restrictions**:
- Corporate networks may block features
- Check firewall settings
- Try different network
- Use VPN if restricted

## 📋 Error Code Reference

### Common Error Codes

**AI Model Errors**:
- `ERR_AI_MODEL_UNAVAILABLE`: Model not downloaded or incompatible
- `ERR_AI_RESOURCE_LIMIT`: Insufficient system resources
- `ERR_AI_PERMISSION_DENIED`: Missing aiLanguageModelOriginTrial permission
- `ERR_AI_TIMEOUT`: Request took too long

**Extension Errors**:
- `ERR_EXTENSION_CONTEXT`: Extension context invalid
- `ERR_PERMISSION_DENIED`: Missing required permission
- `ERR_CONTENT_SCRIPT`: Content script failed to inject
- `ERR_STORAGE_QUOTA`: Storage limit exceeded

**API Errors**:
- `ERR_API_UNAVAILABLE`: Chrome API not available
- `ERR_NETWORK_FAILED`: Network request failed
- `ERR_PARSING_FAILED`: Failed to parse response
- `ERR_VALIDATION_FAILED`: Input validation failed

### Understanding Error Messages

**Format**:
```
[WriteBee] ErrorType: Description (ErrorCode)
Example: [WriteBee] AI Error: Model not available (ERR_AI_MODEL_UNAVAILABLE)
```

**What to Include When Reporting**:
1. Complete error message
2. Steps to reproduce
3. Chrome version
4. System specifications
5. Other extensions installed

## 🆘 Getting Help

### Self-Help Resources

1. **This Troubleshooting Guide**
2. **GitHub Issues**: Search existing issues
3. **README.md**: Basic documentation
4. **User Guide**: Detailed feature explanations

### When to Ask for Help

**Ask if**:
- Issue not covered in this guide
- Tried all suggested solutions
- Error persists across multiple sites
- System meets all requirements

**Don't ask if**:
- Chrome version < 138
- Haven't enabled required flags
- Haven't downloaded AI model
- Haven't tried basic troubleshooting

### How to Ask for Help

**Provide This Information**:

1. **Error Details**:
   - Exact error message
   - When it occurs
   - Steps to reproduce

2. **System Information**:
   - Chrome version (`chrome://version`)
   - Operating system
   - RAM and storage available
   - WriteBee version

3. **What You've Tried**:
   - Troubleshooting steps attempted
   - Works/doesn't work on which sites
   - Other extensions disabled?

4. **Additional Context**:
   - Screenshots or screen recordings
   - Console error output
   - Network tab information

**Where to Ask**:
1. **GitHub Issues**: Best for technical issues
2. **Community Forum**: For questions and discussions
3. **Email**: For sensitive or private issues

## 🔄 Known Issues & Limitations

### Current Limitations

1. **Language Support**:
   - Grammar checker: English only
   - Some features: 6 primary languages
   - Full translation: 100+ languages via Chrome

2. **Platform Support**:
   - Some sites update frequently breaking integration
   - Mobile browsers not supported
   - Some enterprise sites may block extensions

3. **Performance**:
   - First AI request slow (model loading)
   - Large PDFs take time to process
   - Very long videos may time out

4. **Technical**:
   - Requires Chrome 138+
   - Needs 22GB storage for model
   - Some corporate networks block features

### Workarounds

**For Large Documents**:
- Split into smaller sections
- Use hierarchical summarization
- Process in parts
- Export and combine results

**For Slow Performance**:
- Use Chrome Canary
- Close other tabs
- Restart Chrome periodically
- Ensure sufficient RAM

**For Platform Issues**:
- Use classic view if available
- Report layout changes
- Use alternative platforms when possible
- Check for platform updates

## 🚀 Proactive Maintenance

### Regular Maintenance Tasks

**Weekly**:
1. Check for Chrome updates
2. Clear browser cache if experiencing issues
3. Export important chat history
4. Backup custom prompts

**Monthly**:
1. Check WriteBee for updates
2. Review and clean up stored data
3. Test all major features
4. Update troubleshooting knowledge

**As Needed**:
1. Clear WriteBee storage if corrupted
2. Reinstall if persistent issues
3. Report bugs when found
4. Update system if requirements increase

### Performance Optimization

**Browser Settings**:
1. Enable hardware acceleration
2. Increase cache size if storage available
3. Use Chrome flags for performance
4. Keep Chrome updated

**System Settings**:
1. Ensure sufficient free storage
2. Close unnecessary background apps
3. Consider RAM upgrade if consistently slow
4. Use SSD for better performance

**WriteBee Settings**:
1. Adjust cache settings based on usage
2. Disable unused platform integrations
3. Set appropriate performance limits
4. Use efficient prompt templates

---

*This troubleshooting guide is regularly updated. Check the [GitHub repository](https://github.com/yourusername/writebee) for the latest information and solutions.*