# WriteBee - On-Device AI Assistant for Chrome 🐝

<div align="center">

[![Chrome Version](https://img.shields.io/badge/Chrome-138%2B-yellow?logo=googlechrome)](https://www.google.com/chrome/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.2-brightgreen.svg)](manifest.json)

**Transform your browsing experience with powerful on-device AI capabilities**

[English Documentation](#english-documentation) • [Documentación en Español](#documentación-en-español) • [Features](#-features) • [Installation](#-installation)

</div>

---

## 📋 Overview

WriteBee is an advanced Chrome extension that brings cutting-edge AI capabilities directly to your browser using Chrome's built-in AI APIs. Process text, analyze images, transcribe audio, chat with web pages and PDFs - all running locally on your device with complete privacy.

<div align="center">
  <img src="imagenes/toolbar.png" alt="Toolbar Interface" width="600"/>
  <br/><em>WriteBee Floating Toolbar with AI Actions</em>
</div>

---

## English Documentation

### 📚 Complete English Documentation
- **[README_EN.md](README_EN.md)** - Full documentation with features, installation, usage, and technical details
- **[PROJECT_DETAILS_EN.md](PROJECT_DETAILS_EN.md)** - Project overview, architecture, and development details
- **[INSTALLATION_GUIDE_EN.md](INSTALLATION_GUIDE_EN.md)** - Step-by-step installation and troubleshooting
- **[USER_GUIDE_EN.md](USER_GUIDE_EN.md)** - Comprehensive user guide with examples and tips

### Quick Start (English)
1. **Enable Chrome AI Features** (chrome://flags)
2. **Load the extension** (chrome://extensions → Load unpacked)
3. **Wait for AI model download** (10-30 minutes)
4. **Start using WriteBee** on any webpage

For detailed instructions, see [INSTALLATION_GUIDE_EN.md](INSTALLATION_GUIDE_EN.md)

---

## Documentación en Español

### 📚 Documentación Completa en Español
- **[readme.md](readme.md)** - Documentación completa en español
- **[project-details.md](project-details.md)** - Detalles del proyecto en español

### Inicio Rápido (Español)
1. **Habilitar funciones AI de Chrome** (chrome://flags)
2. **Cargar la extensión** (chrome://extensions → Cargar descomprimida)
3. **Esperar descarga del modelo AI** (10-30 minutos)
4. **Comenzar a usar WriteBee** en cualquier página web

---

## ✨ Key Features

### 🤖 AI-Powered Text Processing
- **Summarize, Translate, Rewrite, Explain** any text
- **Grammar Check** with advanced error correction
- **Expand Text** and generate new content

### 🎙️ Audio & Voice Processing
- **Voice Input** with transcription
- **Audio Summarization** of spoken content

### 🖼️ Image Understanding & OCR
- **Extract text from images** (OCR)
- **Describe and explain images** with AI
- **Context-aware image actions**

### 📄 PDF Support with RAG
- **Chat with PDFs** using Retrieval-Augmented Generation
- **Upload and analyze** any PDF document
- **Extract key information** automatically

### 🎯 Platform Integrations
- **Gmail & Outlook**: AI email composer with 15+ templates
- **YouTube**: Automatic video summarization
- **LinkedIn & Twitter**: Professional content creation
- **GitHub**: Repository analysis and code understanding
- **Google Search**: Result summarization

### 💬 Intelligent Chat
- **Chat with web pages** using RAG technology
- **Side panel assistant** with conversation history
- **Prompt library** with pre-built and custom templates

---

## 🚀 Quick Installation

### System Requirements
- **Chrome 138+** (Canary/Dev recommended)
- **22+ GB free space** for AI model
- **Windows 10/11, macOS 13+, Linux, ChromeOS**

### Installation Steps
```bash
# 1. Clone repository (optional)
git clone https://github.com/yourusername/writebee.git
cd writebee

# 2. Enable Chrome AI flags:
#    chrome://flags/#optimization-guide-on-device-model → Enabled BypassPerfRequirement
#    chrome://flags/#prompt-api-for-gemini-nano → Enabled

# 3. Load extension:
#    chrome://extensions → Enable Developer mode → Load unpacked → Select WriteBee folder

# 4. Wait for AI model download (monitor at chrome://on-device-internals)
```

---

## 🔧 Technology Stack

| Component | Technology |
|-----------|------------|
| **Extension Framework** | Chrome Extension Manifest V3 |
| **AI Engine** | Chrome AI API (Gemini Nano) |
| **Programming Language** | Vanilla JavaScript (ES6+) |
| **PDF Processing** | PDF.js |
| **UI Framework** | HTML5, CSS3, Vanilla JS |
| **Storage** | chrome.storage.local API |

---

## 📖 Quick Usage Examples

### Text Processing
1. **Select text** on any webpage
2. **Choose action** from floating toolbar
3. **View results** in side panel

### Email Composition (Gmail/Outlook)
1. **Click Compose** in Gmail/Outlook
2. **Click "AI WriteBee"** button
3. **Choose template** and describe email
4. **Generate and insert** professional email

### PDF Analysis
1. **Open WriteBee side panel**
2. **Upload PDF file**
3. **Ask questions** about content
4. **Get accurate answers** based on document

### YouTube Summaries
1. **Open YouTube video**
2. **Click "Video Summary"** button
3. **Get hierarchical summary** with timestamps

---

## 🛡️ Privacy & Security

### Our Commitment
- ✅ **100% On-Device Processing** - No data sent to cloud
- ✅ **No API Keys Required** - Uses Chrome's built-in AI
- ✅ **Local Storage Only** - Your data stays on your device
- ✅ **No Tracking** - No analytics or telemetry

### Permissions
- **ActiveTab**: To inject AI tools into web pages
- **Storage**: To save chat history locally
- **Scripting**: To modify page content for AI features
- **Microphone**: For voice input (optional)

---

## 🤝 Contributing

We welcome contributions! Please see our contributing guidelines in the documentation.

### How to Contribute
1. **Report Issues**: Use GitHub Issues with detailed reproduction steps
2. **Request Features**: Suggest new features with use cases
3. **Submit Code**: Follow existing code style and add tests
4. **Improve Documentation**: Help translate or clarify documentation

---

## 📞 Support & Contact

- **GitHub Issues**: [Report bugs or request features](https://github.com/yourusername/writebee/issues)
- **Documentation**: [Full English Documentation](README_EN.md)
- **Spanish Documentation**: [Documentación Completa](readme.md)

---

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details.

---

<div align="center">

**Made with ❤️ by the WriteBee Team**

🐝 **AI that works for you, privately.** 🐝

[⬆ Back to Top](#writebee---on-device-ai-assistant-for-chrome-)

</div>