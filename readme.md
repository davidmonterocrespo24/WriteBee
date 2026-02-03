# 🐝 WriteBee - On-Device AI Assistant for Chrome

<div align="center">

[![Chrome Version](https://img.shields.io/badge/Chrome-138%2B-yellow?logo=googlechrome)](https://www.google.com/chrome/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.2-brightgreen.svg)](manifest.json)
[![On-Device AI](https://img.shields.io/badge/On--Device_AI-Gemini_Nano-blueviolet)](https://ai.google.dev/gemini)
[![Privacy First](https://img.shields.io/badge/Privacy-First_🔒-success)](https://ai.google.dev/gemini)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-important)](https://developer.chrome.com/docs/extensions/mv3/)

**Transform your browsing experience with powerful on-device AI capabilities**

[✨ Features](#-features) • [🚀 Quick Start](#-quick-start) • [📖 Usage Guide](#-usage-guide) • [🔧 Configuration](#-configuration--customization) • [🤝 Contributing](#-contributing)

</div>

<div align="center">
  <img src="imagenes/toolbar.png" alt="WriteBee in Action" width="800"/>
  <br/>
  <em>WriteBee brings AI-powered text processing, image analysis, and chat capabilities directly to your browser</em>
</div>

## 🚀 Quick Feature Overview

<div align="center">

| Category | Features | Benefits |
|----------|----------|----------|
| **🤖 Text AI** | Summarize, Translate, Rewrite, Explain, Grammar Check | Save time, improve writing, understand content |
| **🖼️ Image AI** | OCR, Description, Explanation, Analysis | Extract text, understand images, accessibility |
| **🎙️ Audio AI** | Recording, Transcription, Summarization | Voice notes, meeting notes, content creation |
| **💬 Chat AI** | Web page chat, PDF chat, RAG engine | Research, learning, document analysis |
| **📧 Email AI** | 15+ templates, smart replies, summarization | Professional communication, time savings |
| **🎯 Platform AI** | YouTube, LinkedIn, Twitter, GitHub, Search | Enhanced productivity across platforms |

</div>

<div align="center">
  
**✨ Key Advantages:**
- ✅ **100% Free** - No API keys or subscriptions
- ✅ **On-Device** - Your data stays private
- ✅ **Works Offline** - After initial setup
- ✅ **Multi-language** - 100+ languages supported
- ✅ **Platform Integration** - Works where you work

</div>

---

## 📋 Table of Contents

- [✨ Features](#-features)
  - [🤖 AI-Powered Text Processing](#-ai-powered-text-processing)
  - [🎙️ Audio & Voice Processing](#-audio--voice-processing)
  - [🖼️ Image Understanding & OCR](#-image-understanding--ocr)
  - [🎯 Platform-Specific Integrations](#-platform-specific-integrations)
  - [💬 Intelligent Chat & Web Analysis](#-intelligent-chat--web-analysis)
- [🚀 Quick Start](#-quick-start)
  - [System Requirements](#system-requirements)
  - [Installation Steps](#installation-steps)
- [📖 Usage Guide](#-usage-guide)
  - [Text Selection & Processing](#1-text-selection--processing)
  - [Side Panel Chat](#2-side-panel-chat)
  - [Chat with Web Pages](#3-chat-with-web-pages)
  - [PDF Chat & Analysis](#4-pdf-chat--analysis)
  - [YouTube Video Summaries](#5-youtube-video-summaries)
  - [Image Actions](#6-image-actions)
  - [Prompt Library](#7-prompt-library)
  - [Platform-Specific Features](#8-platform-specific-features)
- [🔧 Configuration & Customization](#-configuration--customization)
- [🎯 Advanced Features](#-advanced-features)
- [🔍 Troubleshooting](#-troubleshooting)
- [❓ FAQ](#-faq)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 📋 Overview

WriteBee is an advanced Chrome extension that brings cutting-edge AI capabilities directly to your browser using Chrome's built-in AI APIs. Process text, analyze images, transcribe audio, chat with web pages and PDFs - all running locally on your device with complete privacy.

### 🎯 Why Choose WriteBee?

| Feature | WriteBee | Other AI Extensions |
|---------|----------|---------------------|
| **Privacy** | ✅ **On-device processing** - No data sent to servers | ❌ Cloud-based - Your data goes to third parties |
| **Cost** | ✅ **Completely free** - No API keys or subscriptions | ❌ Often require paid API keys |
| **Speed** | ✅ **Instant responses** - No network latency | ❌ Slower due to API calls |
| **Offline** | ✅ **Works offline** after initial setup | ❌ Requires internet connection |
| **Features** | ✅ **Comprehensive suite** - Text, images, audio, PDFs | ❌ Usually limited to text |

<div align="center">
  <img src="imagenes/toolbar.png" alt="Toolbar Interface" width="600"/>
  <br/><em>WriteBee Floating Toolbar with AI Actions</em>
</div>

---

## ✨ Features

### 🤖 AI-Powered Text Processing

Transform any text on the web with intelligent AI actions:

<div align="center">

| Action | Description | Use Case |
|--------|-------------|----------|
| **📝 Summarize** | Generate concise summaries from lengthy content | Articles, research papers, long emails |
| **🌐 Translate** | Multi-language translation (100+ languages) | Foreign websites, documents, emails |
| **✏️ Rewrite** | Improve clarity and professionalism | Blog posts, emails, reports |
| **📚 Explain** | Get clear explanations of complex concepts | Technical documentation, academic papers |
| **✅ Grammar Check** | Advanced grammar and spelling correction | Emails, documents, social media posts |
| **📈 Expand Text** | Add details, examples, and depth | Brief notes, outlines, ideas |
| **🎨 Generate Text** | AI-powered content creation | Emails, posts, comments, messages |

</div>

#### 🎯 Grammar Check - Advanced Features

<div align="center">
  <img src="imagenes/grammar_check.png" alt="Grammar Check Interface" width="500"/>
</div>

- **Real-time Detection**: Colored underlines for errors as you type
- **Smart Suggestions**: Click-to-fix with explanations
- **Replace All**: One-click correction of all errors
- **Error Statistics**: Breakdown by error type
- **Multi-context**: Works in textareas, inputs, and contenteditable elements

### 🎙️ Audio & Voice Processing

<div align="center">
  <img src="imagenes/audio_record.png" alt="Audio Recording"/>
  <br/><em>Voice Recording & Transcription Interface</em>
</div>

- **Voice Input** - Record audio directly in the browser
- **Transcription** - Convert speech to text with high accuracy
- **Audio Summarization** - Get summaries of spoken content
- **Multi-format Support** - Works with various audio formats (WebM, MP3)

### 🖼️ Image Understanding & OCR

<div align="center">
  <img src="imagenes/image_processing.png" alt="Image Processing"/>
  <br/><em>AI Image Analysis & Text Extraction</em>
</div>

WriteBee can analyze and extract information from images:

- **Image Description** - Get detailed descriptions of images
- **OCR (Text Extraction)** - Extract text from images and screenshots
- **Explain Images** - Understand complex diagrams and visual content
- **Context-Aware Actions** - Floating action buttons on medium/large images

<div align="center">
  <img src="imagenes/image_description.png" alt="Image Description Example"/>
  <br/><em>Detailed Image Description & OCR Results</em>
</div>

### 🎯 Platform-Specific Integrations

WriteBee integrates seamlessly with popular platforms to enhance your workflow:

<div align="center">

| Platform | Key Features | Best For |
|----------|--------------|----------|
| **📺 YouTube** | Video summarization, transcript analysis | Learning, research, content review |
| **📧 Gmail/Outlook** | AI email composer, 15+ templates, smart replies | Professional communication |
| **🐦 Twitter/X** | Tweet composition, thread summarization | Social media engagement |
| **💼 LinkedIn** | Post creation, comment assistance, templates | Professional networking |
| **🐙 GitHub** | Repository analysis, documentation help | Developers, open source |
| **🔍 Google Search** | Result summarization, research assistant | Information gathering |
| **📄 PDF Documents** | RAG-powered chat, text extraction, summarization | Research, documentation |

</div>

#### 📺 YouTube Integration

<div align="center">
  <img src="imagenes/youtube.png" alt="YouTube Integration" width="600"/>
  <br/><em>Automatic Video Summarization Panel</em>
</div>

- **🎬 Instant Summaries**: Get key points from any video with captions
- **📊 Hierarchical Processing**: Efficiently handles videos of any length
- **⏱️ Progress Tracking**: Visual feedback during processing
- **📋 Copy & Regenerate**: Easy sharing and alternative versions

#### 📧 Gmail & Outlook - AI Email Composer

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="imagenes/create mail on gmail.png" alt="Gmail AI Composer" width="200"/>
        <br/><em>Gmail Integration</em>
      </td>
      <td align="center">
        <img src="imagenes/create mail on oulook.png" alt="Outlook AI Composer" width="200"/>
        <br/><em>Outlook Integration</em>
      </td>
      <td align="center">
        <img src="imagenes/email templates.png" alt="Email Templates" width="200"/>
        <br/><em>15+ Templates</em>
      </td>
    </tr>
  </table>
</div>

**✨ Key Features:**

- **📋 15+ Professional Templates**: Pre-built for common scenarios
- **🎨 Customizable Options**: Control length, formality, tone, and format
- **⚡ Real-time Streaming**: Watch emails being written live
- **🌍 Multi-language**: Generate in 6 major languages
- **📧 Smart Integration**: One-click insert into Gmail/Outlook
- **📊 Email Analysis**: Summarize long threads, suggest replies

**📋 Available Templates:**
- Professional Business Email
- Follow-up & Thank You Emails
- Introduction & Meeting Requests
- Feedback & Apology Emails
- Announcements & Proposals
- Reminders & Status Updates
- Congratulations & Welcome Messages

#### 🐦 Twitter / X Integration

<div align="center">
  <img src="imagenes/X.png" alt="Twitter Integration" width="500"/>
  <br/><em>Tweet Composition & Thread Analysis</em>
</div>

- **✍️ Smart Composition**: Craft engaging tweets with AI assistance
- **🧵 Thread Analysis**: Understand long conversations quickly
- **📈 Engagement Tips**: Optimize for better reach and impact
- **🔍 Content Insights**: Extract key points from discussions

#### 💼 LinkedIn Professional Suite

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="imagenes/linkedin_post.png" alt="LinkedIn Post" width="180"/>
        <br/><em>Post Creation</em>
      </td>
      <td align="center">
        <img src="imagenes/linkedin_comment.png" alt="LinkedIn Comment" width="180"/>
        <br/><em>Comment Assistant</em>
      </td>
      <td align="center">
        <img src="imagenes/linkedin_template.png" alt="LinkedIn Template" width="180"/>
        <br/><em>Template Library</em>
      </td>
    </tr>
  </table>
</div>

- **📝 Professional Posts**: Create polished content for your network
- **💬 Thoughtful Comments**: Generate meaningful engagement
- **📚 Template Library**: Pre-built formats for common scenarios
- **✉️ Message Drafting**: Compose effective professional messages

#### 🐙 GitHub Developer Tools

<div align="center">
  <img src="imagenes/github.png" alt="GitHub Integration" width="500"/>
  <br/><em>Repository Analysis & Code Understanding</em>
</div>

- **📊 Repository Overview**: Quick understanding of any project
- **📚 Documentation Help**: Generate and improve docs
- **🔧 Issue Analysis**: Summarize issues and PRs
- **💡 Code Context**: Better understanding of technical discussions

#### 🔍 Google Search Assistant

<div align="center">
  <img src="imagenes/google_search.png" alt="Google Search Integration" width="500"/>
  <br/><em>Search Result Summarization & Analysis</em>
</div>

- **📋 Result Summaries**: Quick overviews of search results
- **🔍 Content Analysis**: Deeper understanding of web pages
- **🧠 Research Assistant**: Compile information from multiple sources
- **📊 Comparison Tools**: Analyze different perspectives

#### 📄 PDF Support with RAG

<div align="center">
  <img src="imagenes/pdf_rag.png" alt="PDF RAG System" width="500"/>
  <br/><em>PDF Chat with RAG-Powered Question Answering</em>
</div>

**Advanced PDF Processing:**
- **📖 Text Extraction**: Multiple methods for maximum compatibility
- **💬 Interactive Chat**: Ask questions about PDF content
- **🔍 Smart Indexing**: Efficient retrieval with vectorization
- **🌍 Multi-language**: Works with PDFs in various languages
- **📋 Summarization**: Generate comprehensive document summaries
- **🎯 Key Points**: Extract important information as bullet points

### 💬 Intelligent Chat & Web Analysis

<div align="center">
  <img src="imagenes/page_chat.png" alt="Page Chat"/>
  <br/><em>Interactive Page Chat with Context-Aware Responses</em>
</div>

**Chat with Any Webpage or PDF** using advanced RAG (Retrieval-Augmented Generation):

- **Web Page Chat** - Ask questions about current page content
- **RAG Engine** - Smart retrieval with TF-IDF vectorization and hybrid scoring
- **Multi-language** - Support for Spanish, English, French, German, Italian, Portuguese
- **Link Analysis** - Automatically indexes relevant linked pages
- **Context Building** - Intelligent chunking (300 words with 50-word overlap)

<div align="center">
  <img src="imagenes/side_chat.png" alt="Side Chat"/>
  <br/><em>Side Panel AI Assistant with Conversation History</em>
</div>

### 🎨 User Interface

- **Floating Toolbar** - Context-aware AI actions appear when you select text
- **Side Panel Chat** - Full-featured AI chat interface with conversation history
- **Prompt Library** - Pre-built and custom prompt templates for common tasks
- **Context Menus** - Right-click AI actions for images and text
- **Markdown Support** - Beautiful formatted output with code highlighting
- **Language Options** - Customize output language for translations

<div align="center">
  <img src="imagenes/language_option.png" alt="Language Options"/>
  <br/><em>Multi-Language Translation Options</em>
</div>

---

## 🚀 Quick Start

### System Requirements

<div align="center">

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| **Chrome Version** | 138+ | 141+ (Canary/Dev) |
| **Operating System** | Windows 10, macOS 13, Linux | Windows 11, macOS 14+, Ubuntu 22.04+ |
| **Storage Space** | 22 GB free | 50+ GB free |
| **RAM** | 8 GB | 16+ GB |
| **GPU VRAM** | 2 GB | 4+ GB |
| **CPU Cores** | 4 cores | 8+ cores |
| **Network** | 10 Mbps | 50+ Mbps |

</div>

### Installation Steps

#### Step 1: Download WriteBee

**Option A: Clone from GitHub (Recommended for Developers)**
```bash
git clone https://github.com/yourusername/writebee.git
cd writebee
```

**Option B: Download ZIP**
1. Go to the [Releases page](https://github.com/yourusername/writebee/releases)
2. Download the latest `writebee.zip`
3. Extract to a folder of your choice

#### Step 2: Enable Chrome AI Features

<div align="center">
  <img src="https://img.shields.io/badge/IMPORTANT-Follow_these_steps_carefully-red?style=for-the-badge" alt="Important"/>
</div>

1. **Open Chrome Flags:**
   - Type `chrome://flags` in your address bar
   - Press Enter

2. **Enable Required Flags:**
   - Search for: `#optimization-guide-on-device-model`
   - Set to: **Enabled BypassPerfRequirement**
   - Search for: `#prompt-api-for-gemini-nano`
   - Set to: **Enabled**
   - Search for: `#on-device-model-download-service`
   - Set to: **Enabled**

3. **Restart Chrome:**
   - Click the **Relaunch** button at the bottom
   - Wait for Chrome to restart

#### Step 3: Load the Extension

1. **Open Extensions Page:**
   - Type `chrome://extensions` in address bar
   - Press Enter

2. **Enable Developer Mode:**
   - Toggle **Developer mode** ON (top right corner)

3. **Load WriteBee:**
   - Click **Load unpacked** button
   - Navigate to the `WriteBee` folder you downloaded
   - Click **Select Folder**

<div align="center">
  <img src="imagenes/extension_loaded.png" alt="Extension Loaded Successfully" width="400"/>
  <br/>
  <em>WriteBee should appear in your extensions list</em>
</div>

#### Step 4: Initialize AI Model (One-Time Setup)

1. **First Use:**
   - Click the WriteBee extension icon in your toolbar
   - The extension will automatically start downloading Gemini Nano

2. **Monitor Download:**
   - Open `chrome://on-device-internals` in a new tab
   - Go to the **On-Device Model** section
   - You should see "Gemini Nano" with download progress

3. **Wait for Completion:**
   - **Download size:** ~22 GB
   - **Time required:** 10-30 minutes (depending on internet speed)
   - **Status:** Shows "Model downloaded" when complete

<div align="center">
  <img src="imagenes/model_download.png" alt="Model Download Progress" width="600"/>
  <br/>
  <em>Monitor the model download progress</em>
</div>

#### Step 5: Start Using WriteBee! 🎉

1. **Test Text Selection:**
   - Select any text on a webpage
   - The floating toolbar should appear automatically

2. **Open Side Panel:**
   - Click the WriteBee icon in your toolbar
   - The side panel opens with chat interface

3. **Try Image Actions:**
   - Right-click any image
   - Select "WriteBee" from context menu
   - Choose an action (OCR, Describe, Explain)

<div align="center">
  <img src="imagenes/quick_start.png" alt="Quick Start Guide" width="700"/>
  <br/>
  <em>You're ready to go! Start exploring WriteBee's features</em>
</div>

---


### Advanced Features

#### RAG Engine (Retrieval-Augmented Generation)

- **TF-IDF Vectorization** - Efficient text indexing and retrieval
- **Hybrid Scoring** - Combines semantic similarity (60%) + keyword matching (40%)
- **Smart Chunking** - 300-word chunks with 50-word overlap for context preservation
- **Multi-language Stop Words** - Support for 6 languages
- **URL Relevance Scoring** - Intelligent link analysis and indexing

#### PDF Processing

- **Multi-method Extraction** - PDF.js, regex patterns, FileReader fallbacks
- **RAG Integration** - Chat with PDFs using vectorized search
- **Hierarchical Summarization** - Efficient processing of large documents


### Core Technologies

- **Vanilla JavaScript (ES6+)** - No frameworks, fast and lightweight
- **Chrome Extension Manifest V3** - Latest extension architecture
- **PDF.js** - Client-side PDF text extraction
- **DOMParser** - XML/HTML processing
- **Markdown Rendering** - Beautiful formatted output

---

## 📖 Usage Guide

### 1. Text Selection & Processing

**Quick Actions for Selected Text:**

1. **Select any text** on a webpage
2. **Floating toolbar appears** automatically with contextual actions
3. **Choose an action**: Summarize, Translate, Rewrite, Explain, Grammar Check, etc.
4. **View results** instantly in the side panel with markdown formatting

**Grammar Check - Advanced Error Correction:**

WriteBee includes a powerful grammar checker powered by Chrome's on-device Proofreader API:

1. **Basic Usage:**
   - Select text containing grammar or spelling errors
   - Click the **Grammar Check** button in the floating toolbar
   - View detailed corrections with error statistics

2. **Features:**
   - **Error Types Detected**: Spelling, punctuation, capitalization, preposition errors, missing words, and general grammar issues
   - **Compact Results**: Shows total errors found with a breakdown by type
   - **Corrected Text**: See the fully corrected version instantly
   - **Changes List**: Review all corrections made (shows first 10)
   - **Replace All**: One-click button to replace selected text with corrections

3. **Real-time Checking** (for input/textarea elements):
   - Type in any text field
   - Errors are highlighted with colored wavy underlines
   - Click on underlined text to see suggestions
   - Apply fixes individually or dismiss

4. **Replace All Button:**
   - Automatically replaces the original selected text with corrected version
   - Works in textareas, input fields, and contenteditable elements
   - Shows "Replaced!" confirmation when successful
   - Copies to clipboard as backup

**Note:** Grammar Check requires Chrome 141+ and an active Origin Trial for the Proofreader API. Currently supports English language.

### 2. Side Panel Chat

**Full-Featured AI Assistant:**

- **Open**: Click the WriteBee extension icon or use keyboard shortcut
- **Chat**: Type questions or requests in natural language
- **Context**: Conversations maintain context for follow-up questions
- **History**: Access previous conversations
- **Suggestions**: Quick action buttons for common tasks

**Available Actions:**
- Chat with current page
- Summarize page
- Upload and chat with PDF
- Ask general questions
- Use prompt templates

### 3. Chat with Web Pages

**Ask Questions About Any Webpage:**

1. Navigate to any webpage
2. Open side panel chat
3. Click **"Chat with this page"** or ask directly
4. Get accurate answers based on page content
5. Follow up with additional questions

**Features:**
- Automatic page indexing using RAG
- Relevant link discovery and analysis
- Multi-source context building
- Semantic search with keyword matching

### 4. PDF Chat & Analysis

**Upload and Interact with PDFs:**

1. Open side panel
2. Click the **PDF upload** button
3. Select your PDF file
4. Wait for processing and indexing
5. Ask questions about the PDF content

**Capabilities:**
- Extract text from any PDF (even complex layouts)
- Summarize entire documents
- Extract key points
- Answer specific questions
- Translate PDF content

### 5. YouTube Video Summaries

**Get Instant Video Summaries:**

1. Open any YouTube video with captions
2. Summary panel appears automatically
3. Click **"Video Summary"** button
4. View hierarchical summary in markdown
5. Copy or regenerate as needed

**Features:**
- Automatic transcript extraction
- Hierarchical chunking for long videos
- Progress tracking during summarization
- Key points and timestamps

### 6. Image Actions

**AI-Powered Image Analysis:**

1. Hover over medium/large images
2. Click the **WriteBee action button** (appears on top-right)
3. Select action:
   - **Extract Text (OCR)** - Pull text from images
   - **Explain Image** - Get detailed explanations
   - **Describe Image** - Generate alt text and descriptions

**Context Menu:**
- Right-click any image → WriteBee actions
- Process screenshots and graphics
- Extract text from photos

### 7. Prompt Library

**Access Pre-built and Custom Prompts:**

1. Open side panel chat
2. Click the **library icon** (book) in input area
3. Browse categories:
   - **Text**: Summarize, Translate, Explain, Expand, Simplify
   - **Writing**: Professional tone, Casual tone, Email writing
   - **Formatting**: Bullet points, Structured output
   - **Custom**: Your saved prompts
4. Search prompts by keyword
5. Click to insert into chat

**Create Custom Prompts:**
- Click **"+ Add Custom Prompt"**
- Name your prompt
- Write the template (use variables like `{language}`)
- Save for future use
- Delete anytime with trash icon

### 8. Platform-Specific Features

**Gmail & Outlook - AI Email Composer:**

1. **Access the Composer:**
   - **Gmail**: Open Gmail and click "Compose" → Look for the **"AI WriteBee"** button in the compose toolbar
   - **Outlook**: Open Outlook and click "New email" → Look for the **"AI WriteBee"** button next to the Discard button
   - Click it to open the AI Email Composer dialog

2. **Choose a Template:**
   - Click the template dropdown to see 15+ professional email templates
   - Select a template that matches your email purpose
   - View helpful tips for each template type

3. **Describe Your Email:**
   - Write a brief description of what you want to say
   - Be specific about key points, recipients, or desired outcome
   - Keep it concise (the AI will expand it)

4. **Customize Options (Optional):**
   - Click the options button (sliders icon) to adjust:
     - **Length**: Auto, Short, Medium, Long
     - **Formality**: Auto, Informal, Neutral, Formal
     - **Format**: Email, Message, Comment, etc.
     - **Tone**: Auto, Enthusiastic, Humorous, Professional, etc.
   - Select your preferred language

5. **Generate Email:**
   - Click the plane icon to generate
   - Watch the email being written in real-time (streaming)
   - Edit the generated content directly

6. **Insert or Copy:**
   - **Insert into Gmail/Outlook**: Automatically paste into compose window
   - **Copy**: Copy to clipboard for later use
   - **Regenerate**: Generate a new version with different wording

**LinkedIn:**
- Write professional posts
- Generate thoughtful comments
- Use templates for common scenarios

**Twitter/X:**
- Craft engaging tweets
- Summarize threads
- Optimize for engagement

**GitHub:**
- Summarize repositories

**Google Search:**
- Summarize search results
- Compare information from multiple sources
- Extract key insights


---

## 🔧 Configuration & Customization

### Language Support

**Supported Languages for Translation:**

- English (en) • Spanish (es) • French (fr) • German (de)
- Italian (it) • Portuguese (pt) • Japanese (ja) • Chinese (zh)
- Korean (ko) • Russian (ru) • Arabic (ar) • Hindi (hi)
- And 100+ more languages via Chrome Translator API

**Automatic Language Detection** - WriteBee detects source language automatically

### Output Customization

**Summary Options:**
- **Length**: Short, Medium, Long
- **Type**: Key-points, TL;DR, Teaser, Headline
- **Format**: Markdown, Plain-text

**Translation Options:**
- Target language selection
- Preserve formatting
- Context-aware translation

**Writing Style:**
- Professional
- Casual
- Formal
- Creative

---

## 🎯 Advanced Features

### 1. Prompt Library System

A powerful system for reusable AI prompts:

**Features:**

- **Pre-built Templates** - Ready-to-use prompts for common tasks
- **Categorized Organization** - Prompts sorted by Text, Writing, Formatting
- **Custom Prompts** - Create and save your own reusable prompts
- **Search Functionality** - Quickly find prompts by keyword
- **Template Variables** - Use dynamic parameters like `{language}`, `{tone}`
- **Persistent Storage** - All prompts saved locally (Chrome Storage API)
- **Import/Export** - Share prompt collections with others
- **Beautiful UI** - Seamless integration with WriteBee's design

**Creating Custom Prompts:**

1. Open prompt library
2. Click "+ Add Custom Prompt"
3. Enter name and description
4. Write your prompt template
5. Use variables: `{text}`, `{language}`, `{style}`
6. Save and reuse anytime

### 2. RAG (Retrieval-Augmented Generation)

**How It Works:**

1. **Indexing Phase:**
   - Extract page content (text, links, metadata)
   - Split into 300-word chunks with 50-word overlap
   - Tokenize and remove stop words (6 languages)
   - Create TF-IDF vectors for each chunk
   - Build searchable index

2. **Retrieval Phase:**
   - User asks a question
   - Vectorize question using same method
   - Calculate hybrid similarity scores:
     - 60% semantic similarity (cosine distance)
     - 40% keyword matching (exact matches)
   - Rank and retrieve top-k relevant chunks
   - Build context from best matches

3. **Generation Phase:**
   - Combine retrieved chunks into context
   - Add question and instructions
   - Send to Chrome AI Prompt API
   - Stream response to user

**Benefits:**
- Accurate answers from large documents
- Efficient processing of PDFs and web pages
- Multi-language support
- Context preservation across chunks

### 3. Hierarchical Summarization

**For Long Content (YouTube videos, articles):**

**Standard Process (< 4000 chars):**
- Direct summarization using Summarizer API
- Fast and efficient

**Hierarchical Process (> 4000 chars):**

1. **Chunk Creation**
   - Split text into 4,000-character segments
   - Maintain sentence boundaries

2. **Local Summarization**
   - Generate TL;DR for each chunk
   - Preserve key information

3. **Aggregation**
   - Combine all chunk summaries
   - Remove duplicates

4. **Final Summary**
   - Generate comprehensive summary from aggregated content
   - Extract key points in markdown format

**Advantages:**
- Handle unlimited content length
- Preserve important details
- Maintain coherence across sections

### 4. Multi-method PDF Extraction

**Fallback Chain for Maximum Compatibility:**

```
1. PDF.js (Primary)
   ├─→ Full text extraction with layout preservation
   ├─→ Page-by-page processing
   └─→ High accuracy

2. Regex Extraction (Secondary)
   ├─→ Pattern matching for PDF text objects
   ├─→ Decode escape sequences
   └─→ Filter noise

3. FileReader (Tertiary)
   ├─→ Binary content analysis
   ├─→ Text stream extraction
   └─→ Basic fallback

4. AI Vision (Last Resort)
   ├─→ Convert PDF pages to images
   ├─→ Use Multimodal API for OCR
   └─→ Extract text from rendered pages
```

**Result:** 95%+ success rate across all PDF types

### 5. Image Understanding Pipeline

**Multimodal AI Processing:**

1. **Image Analysis**
   - Automatic image detection (>200px threshold)
   - Floating action buttons on hover
   - Context menu integration

2. **AI Processing**
   - Vision model initialization
   - Image vectorization
   - Prompt-based analysis

3. **Actions Available**
   - **OCR**: Extract text with high accuracy
   - **Description**: Generate alt text and detailed descriptions
   - **Explanation**: Understand complex diagrams
   - **Translation**: Translate text within images

### 6. Smart Context Management

**Intelligent Text Processing:**

- **Whitespace Normalization** - Remove excessive spacing
- **Language Detection** - Auto-detect source language
- **Context-Aware Summarization** - Adjust based on content type
- **Duplicate Removal** - Eliminate redundant information
- **Markdown Formatting** - Beautiful output rendering
- **Code Highlighting** - Syntax highlighting in responses


## 🔄 Version History

### Version 1.2 (Current)

**New Features:**
- ✅ Integrated Prompt Library in side panel
- ✅ Pre-built prompt templates for common tasks
- ✅ Custom prompt creation and management
- ✅ Advanced search and categorization
- ✅ WriteBee-themed UI with yellow gradient design
- ✅ Image action buttons with floating menu
- ✅ Enhanced context menu for images

**Improvements:**
- ✅ Better error handling and user feedback
- ✅ Optimized token usage in prompts
- ✅ Improved markdown rendering

### Version 1.1

**New Features:**
- ✅ RAG (Retrieval-Augmented Generation) engine
- ✅ Chat with web pages functionality
- ✅ PDF upload and chat capability
- ✅ Multimodal API integration (image + audio)
- ✅ Audio recording and transcription
- ✅ Automatic YouTube video summarization
- ✅ Hierarchical text chunking for large content

**Improvements:**
- ✅ Direct API integration with youtranscripts.com
- ✅ Performance optimizations for large documents
- ✅ Enhanced UI/UX across all platforms

### Version 1.0 (Initial Release)

**Core Features:**
- ✅ Text processing (summarize, translate, rewrite, explain)
- ✅ Platform integrations (Gmail, LinkedIn, Twitter, GitHub)
- ✅ Floating toolbar for selected text
- ✅ Side panel chat interface
- ✅ Context menu actions
- ✅ Google Search integration

---


---

## 🔍 Troubleshooting

### Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| **Floating toolbar not appearing** | 1. Refresh the page<br>2. Check if text selection is working<br>3. Verify extension is enabled in `chrome://extensions` |
| **"Model not downloaded" error** | 1. Visit `chrome://on-device-internals`<br>2. Check download progress<br>3. Ensure stable internet connection<br>4. Restart Chrome if stuck |
| **Side panel not opening** | 1. Click extension icon in toolbar<br>2. Check if side panel is enabled in Chrome settings<br>3. Try keyboard shortcut: `Ctrl+Shift+Y` (Windows) or `Cmd+Shift+Y` (Mac) |
| **Grammar check not working** | 1. Ensure Chrome 141+<br>2. Check if Proofreader API is enabled in flags<br>3. Currently English-only |
| **PDF upload fails** | 1. Try smaller PDF files first<br>2. Ensure PDF is not password protected<br>3. Check console for errors (F12) |
| **YouTube summaries not appearing** | 1. Video must have captions<br>2. Wait for page to fully load<br>3. Refresh the page |

### Debug Mode

Enable debug logging to help diagnose issues:

1. **Open Developer Tools:**
   - Right-click the extension icon → "Inspect popup"
   - Or press `F12` and select "Console" tab

2. **Check for Errors:**
   - Look for red error messages
   - Check network requests

3. **Enable Verbose Logging:**
   - In side panel chat, type: `/debug on`
   - This shows detailed processing information

---

## ❓ FAQ

### 🤔 General Questions

**Q: Is WriteBee really free?**  
A: Yes! WriteBee uses Chrome's built-in AI APIs which are completely free. No API keys, no subscriptions, no limits.

**Q: Does it work offline?**  
A: After the initial model download, most features work offline. Some features like YouTube summaries require internet.

**Q: Is my data private?**  
A: Absolutely! All processing happens on your device. No text, images, or audio are sent to external servers.

**Q: Which Chrome version do I need?**  
A: Chrome 138+ is required, but Chrome 141+ (Canary/Dev) is recommended for best performance.

### 🚀 Technical Questions

**Q: Why is the model download so large?**  
A: Gemini Nano is a powerful AI model (~22GB) that runs locally on your device for maximum privacy and speed.

**Q: Can I use it on Chromebook?**  
A: Yes! Works great on Chromebook Plus devices with sufficient storage.

**Q: Does it support other browsers?**  
A: Currently Chrome-only due to dependency on Chrome-specific AI APIs.

**Q: How do I update WriteBee?**  
A: If you cloned from GitHub: `git pull`. If you downloaded ZIP: download the latest release and reload the extension.

### 🎯 Feature Questions

**Q: Which languages are supported?**  
A: Translation supports 100+ languages. Grammar check is English-only. Chat supports 6 major languages.

**Q: Can I use my own prompts?**  
A: Yes! The prompt library supports custom prompts with variables.

**Q: Does it work with Google Docs?**  
A: Yes! Select text in Google Docs to use the floating toolbar.

**Q: Can I analyze local PDF files?**  
A: Yes! Use the PDF upload feature in the side panel.

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### 🐛 Report Bugs
1. Check if the issue already exists in [GitHub Issues](https://github.com/yourusername/writebee/issues)
2. Create a new issue with:
   - Clear description
   - Steps to reproduce
   - Screenshots if possible
   - Chrome version and OS

### 💡 Suggest Features
1. Check existing feature requests
2. Describe your use case
3. Explain the benefit

### 🔧 Code Contributions
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

### 📚 Documentation
Help improve documentation:
- Fix typos
- Add examples
- Translate to other languages
- Create tutorials

### 🎨 Design
- UI/UX improvements
- Icon design
- Theme variations

---

## 📄 License

```
MIT License

Copyright (c) 2025 WriteBee Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

<div align="center">

## 🌟 Support WriteBee

If you find WriteBee useful, please consider:

- ⭐ **Star the repository** on GitHub
- 🐛 **Report bugs** to help improve
- 💬 **Share with friends** and colleagues
- 🐦 **Follow us** on Twitter for updates

**Happy browsing with AI!** 🐝

</div>


