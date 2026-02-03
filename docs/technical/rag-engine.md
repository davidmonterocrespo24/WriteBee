# RAG Engine Technical Documentation

## Overview

WriteBee's Retrieval-Augmented Generation (RAG) engine is a client-side implementation that enables intelligent question answering and conversation with web pages and PDF documents. Unlike traditional RAG systems that run on servers, our engine operates entirely in the browser, ensuring user privacy and eliminating network latency.

## Architecture

### System Design

```
┌─────────────────────────────────────────────────────────────┐
│                      RAG Engine Pipeline                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│  │ Document │    │ Chunking │    │ Vector-  │    │  Index   │ │
│  │  Input   │───▶│  Engine  │───▶│ ization  │───▶│  Storage │ │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│                                                             │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│  │  Query   │    │ Retrieval│    │ Context  │    │ Response │ │
│  │  Input   │───▶│  Engine  │───▶│  Builder │───▶│ Generator│ │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Components

1. **Document Processor**: Handles different document types (HTML, PDF, plain text)
2. **Chunking Engine**: Splits documents into manageable chunks
3. **Vectorization Module**: Converts text to numerical representations
4. **Index Storage**: Stores and retrieves vectorized chunks
5. **Retrieval Engine**: Finds relevant chunks for queries
6. **Context Builder**: Assembles context for AI generation
7. **Response Generator**: Integrates with Chrome AI API

## Implementation Details

### Chunking Strategy

#### Text Chunking Algorithm

```javascript
class TextChunker {
  constructor(options = {}) {
    this.chunkSize = options.chunkSize || 300; // words
    this.chunkOverlap = options.chunkOverlap || 50; // words
    this.sentenceAware = options.sentenceAware !== false;
  }

  /**
   * Split text into chunks with overlap
   */
  chunkText(text) {
    const words = text.split(/\s+/);
    const chunks = [];
    
    for (let i = 0; i < words.length; i += this.chunkSize - this.chunkOverlap) {
      const chunkWords = words.slice(i, i + this.chunkSize);
      
      // Preserve sentence boundaries when possible
      let chunk = chunkWords.join(' ');
      if (this.sentenceAware) {
        chunk = this.adjustToSentenceBoundary(chunk, text, i);
      }
      
      chunks.push({
        text: chunk,
        startIndex: i,
        endIndex: i + chunkWords.length,
        wordCount: chunkWords.length
      });
    }
    
    return chunks;
  }

  /**
   * Adjust chunk to end at sentence boundary
   */
  adjustToSentenceBoundary(chunk, fullText, startIndex) {
    const sentenceEndRegex = /[.!?]\s+/g;
    const chunkEnd = startIndex + chunk.length;
    
    // Find next sentence end after chunk
    const remainingText = fullText.substring(chunkEnd);
    const match = sentenceEndRegex.exec(remainingText);
    
    if (match) {
      const extension = remainingText.substring(0, match.index + match[0].length);
      return chunk + extension;
    }
    
    return chunk;
  }
}
```

#### Hierarchical Chunking for Large Documents

For documents exceeding 10,000 words, we use hierarchical chunking:

```javascript
class HierarchicalChunker {
  async chunkLargeDocument(text, maxChunkSize = 10000) {
    // Level 1: Split into large sections
    const sections = this.splitIntoSections(text, maxChunkSize);
    
    const chunks = [];
    
    for (const section of sections) {
      // Level 2: Further chunk each section
      const sectionChunks = this.chunkText(section.text);
      
      // Add metadata
      sectionChunks.forEach(chunk => {
        chunk.metadata = {
          ...chunk.metadata,
          sectionId: section.id,
          hierarchyLevel: 2
        };
      });
      
      chunks.push(...sectionChunks);
    }
    
    return chunks;
  }
  
  splitIntoSections(text, maxSize) {
    // Split by headings, paragraphs, or fixed size
    const sections = [];
    const paragraphs = text.split(/\n\s*\n/);
    
    let currentSection = { text: '', id: 0 };
    
    for (const paragraph of paragraphs) {
      if (currentSection.text.length + paragraph.length > maxSize) {
        sections.push({ ...currentSection });
        currentSection = { text: '', id: sections.length };
      }
      currentSection.text += paragraph + '\n\n';
    }
    
    if (currentSection.text.trim()) {
      sections.push(currentSection);
    }
    
    return sections;
  }
}
```

### Vectorization

#### TF-IDF Implementation

```javascript
class TFIDFVectorizer {
  constructor(options = {}) {
    this.stopWords = options.stopWords || this.getDefaultStopWords();
    this.normalize = options.normalize !== false;
    this.smoothing = options.smoothing || 1;
  }

  /**
   * Calculate TF-IDF vectors for documents
   */
  fitTransform(documents) {
    // 1. Tokenize and preprocess
    const processedDocs = documents.map(doc => this.preprocess(doc));
    
    // 2. Build vocabulary
    this.vocabulary = this.buildVocabulary(processedDocs);
    
    // 3. Calculate document frequencies
    this.docFrequencies = this.calculateDocumentFrequencies(processedDocs);
    
    // 4. Calculate TF-IDF vectors
    const vectors = processedDocs.map(doc => this.vectorize(doc));
    
    return {
      vectors,
      vocabulary: this.vocabulary,
      docFrequencies: this.docFrequencies
    };
  }

  /**
   * Vectorize a single document
   */
  vectorize(document) {
    const tokens = this.tokenize(document);
    const termFrequencies = this.calculateTermFrequencies(tokens);
    const vector = new Array(this.vocabulary.length).fill(0);
    
    tokens.forEach(token => {
      const index = this.vocabulary.indexOf(token);
      if (index !== -1) {
        const tf = termFrequencies[token];
        const df = this.docFrequencies[token] || this.smoothing;
        const idf = Math.log((this.totalDocuments + this.smoothing) / 
                           (df + this.smoothing)) + 1;
        
        vector[index] = tf * idf;
      }
    });
    
    if (this.normalize) {
      return this.normalizeVector(vector);
    }
    
    return vector;
  }

  /**
   * Calculate cosine similarity between vectors
   */
  cosineSimilarity(vecA, vecB) {
    const dotProduct = vecA.reduce((sum, a, i) => sum + a * vecB[i], 0);
    const normA = Math.sqrt(vecA.reduce((sum, a) => sum + a * a, 0));
    const normB = Math.sqrt(vecB.reduce((sum, b) => sum + b * b, 0));
    
    if (normA === 0 || normB === 0) return 0;
    
    return dotProduct / (normA * normB);
  }

  /**
   * Multi-language stop words
   */
  getDefaultStopWords() {
    return {
      en: ['the', 'and', 'is', 'in', 'to', 'of', 'a', 'that', 'it', 'with'],
      es: ['el', 'la', 'y', 'en', 'de', 'que', 'a', 'los', 'las', 'un'],
      fr: ['le', 'la', 'et', 'en', 'de', 'que', 'à', 'les', 'des', 'un'],
      de: ['der', 'die', 'und', 'in', 'von', 'zu', 'das', 'mit', 'sich'],
      it: ['il', 'la', 'e', 'in', 'di', 'che', 'a', 'per', 'con', 'un'],
      pt: ['o', 'a', 'e', 'em', 'de', 'que', 'do', 'da', 'no', 'com']
    };
  }
}
```

#### Hybrid Scoring System

```javascript
class HybridScorer {
  constructor(options = {}) {
    this.semanticWeight = options.semanticWeight || 0.6;
    this.keywordWeight = options.keywordWeight || 0.4;
    this.minScore = options.minScore || 0.1;
  }

  /**
   * Calculate hybrid score combining semantic and keyword matching
   */
  calculateScore(query, document, semanticScore) {
    const keywordScore = this.calculateKeywordScore(query, document);
    
    const hybridScore = 
      (this.semanticWeight * semanticScore) + 
      (this.keywordWeight * keywordScore);
    
    return Math.max(hybridScore, this.minScore);
  }

  /**
   * Calculate keyword matching score
   */
  calculateKeywordScore(query, document) {
    const queryKeywords = this.extractKeywords(query);
    const docKeywords = this.extractKeywords(document);
    
    const matches = queryKeywords.filter(keyword => 
      docKeywords.includes(keyword)
    ).length;
    
    if (queryKeywords.length === 0) return 0;
    
    return matches / queryKeywords.length;
  }

  /**
   * Extract meaningful keywords (excluding stop words)
   */
  extractKeywords(text) {
    const tokens = text.toLowerCase().split(/\W+/);
    const stopWords = this.getStopWords();
    
    return tokens
      .filter(token => 
        token.length > 2 && 
        !stopWords.includes(token) &&
        /^[a-z]+$/.test(token)
      )
      .slice(0, 10); // Limit to top 10 keywords
  }
}
```

### Index Storage

#### In-Memory Index

```javascript
class VectorIndex {
  constructor() {
    this.documents = [];
    this.vectors = [];
    this.metadata = [];
    this.vectorizer = new TFIDFVectorizer();
  }

  /**
   * Add document to index
   */
  async addDocument(text, metadata = {}) {
    // Chunk the document
    const chunks = this.chunker.chunkText(text);
    
    for (const chunk of chunks) {
      // Vectorize chunk
      const vector = this.vectorizer.vectorize(chunk.text);
      
      // Store
      this.documents.push(chunk.text);
      this.vectors.push(vector);
      this.metadata.push({
        ...metadata,
        chunkId: this.documents.length - 1,
        wordCount: chunk.wordCount,
        startIndex: chunk.startIndex,
        endIndex: chunk.endIndex
      });
    }
    
    // Update vectorizer with new documents
    this.vectorizer.fitTransform(this.documents);
  }

  /**
   * Search for relevant documents
   */
  async search(query, options = {}) {
    const {
      limit = 10,
      threshold = 0.1,
      filters = {}
    } = options;
    
    // Vectorize query
    const queryVector = this.vectorizer.vectorize(query);
    
    // Calculate similarities
    const scores = this.vectors.map((vector, index) => {
      const semanticScore = this.vectorizer.cosineSimilarity(queryVector, vector);
      const hybridScore = this.hybridScorer.calculateScore(
        query, 
        this.documents[index], 
        semanticScore
      );
      
      return {
        index,
        score: hybridScore,
        metadata: this.metadata[index]
      };
    });
    
    // Filter and sort
    const filtered = scores
      .filter(item => item.score >= threshold)
      .filter(item => this.applyFilters(item.metadata, filters))
      .sort((a, b) => b.score - a.score)
      .slice(0, limit);
    
    // Format results
    return filtered.map(item => ({
      text: this.documents[item.index],
      score: item.score,
      metadata: item.metadata
    }));
  }

  /**
   * Apply metadata filters
   */
  applyFilters(metadata, filters) {
    for (const [key, value] of Object.entries(filters)) {
      if (metadata[key] !== value) {
        return false;
      }
    }
    return true;
  }
}
```

#### Persistent Storage

```javascript
class PersistentVectorIndex extends VectorIndex {
  constructor(storageKey = 'rag-index') {
    super();
    this.storageKey = storageKey;
    this.compression = true;
  }

  /**
   * Save index to storage
   */
  async save() {
    const data = {
      documents: this.documents,
      vectors: this.vectors,
      metadata: this.metadata,
      vectorizerState: this.vectorizer.getState(),
      version: '1.0',
      timestamp: Date.now()
    };
    
    // Compress if enabled
    const serialized = this.compression ? 
      this.compress(data) : 
      JSON.stringify(data);
    
    await chrome.storage.local.set({
      [this.storageKey]: serialized
    });
  }

  /**
   * Load index from storage
   */
  async load() {
    const result = await chrome.storage.local.get(this.storageKey);
    
    if (!result[this.storageKey]) {
      return false;
    }
    
    const data = this.compression ?
      this.decompress(result[this.storageKey]) :
      JSON.parse(result[this.storageKey]);
    
    // Validate version
    if (data.version !== '1.0') {
      console.warn('Index version mismatch, rebuilding...');
      return false;
    }
    
    // Restore state
    this.documents = data.documents || [];
    this.vectors = data.vectors || [];
    this.metadata = data.metadata || [];
    this.vectorizer.setState(data.vectorizerState);
    
    return true;
  }

  /**
   * Simple compression (for demonstration)
   */
  compress(data) {
    const json = JSON.stringify(data);
    // In production, use more sophisticated compression
    return btoa(unescape(encodeURIComponent(json)));
  }

  decompress(compressed) {
    try {
      const json = decodeURIComponent(escape(atob(compressed)));
      return JSON.parse(json);
    } catch (error) {
      console.error('Decompression failed:', error);
      return null;
    }
  }
}
```

### Retrieval Engine

#### Multi-Stage Retrieval

```javascript
class MultiStageRetriever {
  constructor(options = {}) {
    this.stages = [
      new SemanticRetriever(options.semantic),
      new KeywordRetriever(options.keyword),
      new MetadataRetriever(options.metadata)
    ];
    this.reranker = new CrossEncoderReranker(options.reranker);
  }

  /**
   * Multi-stage retrieval pipeline
   */
  async retrieve(query, context, options = {}) {
    const candidates = new Set();
    
    // Stage 1: Parallel retrieval from all stages
    const stagePromises = this.stages.map(stage =>
      stage.retrieve(query, context, options)
    );
    
    const stageResults = await Promise.all(stagePromises);
    
    // Combine candidates
    stageResults.forEach(results => {
      results.forEach(result => candidates.add(result));
    });
    
    // Convert to array and deduplicate
    let results = Array.from(candidates);
    results = this.deduplicate(results);
    
    // Stage 2: Rerank if enough candidates
    if (results.length > 1 && this.reranker) {
      results = await this.reranker.rerank(query, results);
    }
    
    // Apply final filters and limits
    results = this.applyFinalFilters(results, options);
    
    return results.slice(0, options.limit || 10);
  }

  /**
   * Deduplicate similar results
   */
  deduplicate(results) {
    const unique = [];
    const seen = new Set();
    
    for (const result of results) {
      const signature = this.getResultSignature(result);
      if (!seen.has(signature)) {
        seen.add(signature);
        unique.push(result);
      }
    }
    
    return unique;
  }

  getResultSignature(result) {
    // Create unique signature based on content and position
    return `${result.metadata.source || ''}:${result.metadata.startIndex || 0}`;
  }
}
```

#### Context Window Management

```javascript
class ContextWindowManager {
  constructor(options = {}) {
    this.maxTokens = options.maxTokens || 4000;
    this.overlapTokens = options.overlapTokens || 200;
    this.priorityScoring = options.priorityScoring || true;
  }

  /**
   * Build context from retrieved chunks
   */
  buildContext(query, retrievedChunks, options = {}) {
    const {
      includeQuery = true,
      format = 'markdown',
      addCitations = true
    } = options;
    
    let context = '';
    let tokenCount = 0;
    
    // Add query if requested
    if (includeQuery) {
      const queryText = `Question: ${query}\n\n`;
      tokenCount += this.countTokens(queryText);
      context += queryText;
    }
    
    // Add relevant chunks in priority order
    const sortedChunks = this.priorityScoring ?
      this.sortByPriority(retrievedChunks, query) :
      retrievedChunks.sort((a, b) => b.score - a.score);
    
    for (const chunk of sortedChunks) {
      const chunkText = this.formatChunk(chunk, format, addCitations);
      const chunkTokens = this.countTokens(chunkText);
      
      // Check if adding would exceed limit
      if (tokenCount + chunkTokens > this.maxTokens) {
        // Try to add partial chunk with overlap
        const remainingTokens = this.maxTokens - tokenCount - this.overlapTokens;
        if (remainingTokens > 100) { // Minimum useful chunk size
          const partialChunk = this.truncateChunk(chunkText, remainingTokens);
          context += partialChunk + '\n\n';
        }
        break;
      }
      
      context += chunkText + '\n\n';
      tokenCount += chunkTokens;
    }
    
    return {
      text: context.trim(),
      tokenCount,
      chunkCount: context.split('\n\n').length - 1
    };
  }

  /**
   * Sort chunks by priority (relevance + position + recency)
   */
  sortByPriority(chunks, query) {
    return chunks.map(chunk => {
      const baseScore = chunk.score || 0;
      const positionScore = this.calculatePositionScore(chunk);
      const recencyScore = this.calculateRecencyScore(chunk);
      const queryRelevance = this.calculateQueryRelevance(chunk, query);
      
      const priorityScore = 
        (baseScore * 0.5) +
        (positionScore * 0.2) +
        (recencyScore * 0.15) +
        (queryRelevance * 0.15);
      
      return { ...chunk, priorityScore };
    }).sort((a, b) => b.priorityScore - a.priorityScore);
  }
}
```

## Performance Optimization

### Caching Strategies

```javascript
class CacheManager {
  constructor(options = {}) {
    this.cache = new Map();
    this.maxSize = options.maxSize || 100;
    this.ttl = options.ttl || 3600000; // 1 hour
    this.compression = options.compression !== false;
  }

  /**
   * Get cached result
   */
  get(key) {
    const entry = this.cache.get(key);
    
    if (!entry) return null;
    
    // Check TTL
    if (Date.now() - entry.timestamp > this.ttl) {
      this.cache.delete(key);
      return null;
    }
    
    return this.compression ? 
      this.decompress(entry.data) : 
      entry.data;
  }

  /**
   * Set cache entry
   */
  set(key, data) {
    // Evict if cache is full (LRU)
    if (this.cache.size >= this.maxSize) {
      const oldestKey = this.getOldestKey();
      this.cache.delete(oldestKey);
    }
    
    const entry = {
      data: this.compression ? this.compress(data) : data,
      timestamp: Date.now(),
      accessCount: 0
    };
    
    this.cache.set(key, entry);
  }

  /**
   * Cache key generation for queries
   */
  generateQueryKey(query, options = {}) {
    const normalizedQuery = query.toLowerCase().trim();
    const optionsHash = this.hashObject(options);
    return `query:${this.hashString(normalizedQuery)}:${optionsHash}`;
  }

  /**
   * Cache key generation for documents
   */
  generateDocumentKey(url, contentHash) {
    return `doc:${this.hashString(url)}:${contentHash}`;
  }
}
```

### Lazy Loading

```javascript
class LazyIndex {
  constructor() {
    this.index = null;
    this.loading = false;
    this.loadPromise = null;
  }

  /**
   * Get index (loads on first access)
   */
  async getIndex() {
    if (this.index) return this.index;
    
    if (this.loading) {
      return this.loadPromise;
    }
    
    this.loading = true;
    this.loadPromise = this.loadIndex()
      .then(index => {
        this.index = index;
        this.loading = false;
        return index;
      })
      .catch(error => {
        this.loading = false;
        this.loadPromise = null;
        throw error;
      });
    
    return this.loadPromise;
  }

  async loadIndex() {
    // Try to load from storage
    const persistentIndex = new PersistentVectorIndex();
    const loaded = await persistentIndex.load();
    
    if (loaded) {
      return persistentIndex;
    }
    
    // Create new index
    return new VectorIndex();
  }

  /**
   * Search with lazy loading
   */
  async search(query, options) {
    const index = await this.getIndex();
    return index.search(query, options);
  }
}
```

## Integration with Chrome AI API

### Prompt Engineering for RAG

```javascript
class RAGPromptBuilder {
  constructor(options = {}) {
    this.systemPrompt = options.systemPrompt || this.getDefaultSystemPrompt();
    this.format = options.format || 'markdown';
    this.includeCitations = options.includeCitations !== false;
  }

  /**
   * Build prompt for RAG-enhanced generation
   */
  buildPrompt(query, context, options = {}) {
    const {
      conversationHistory = [],
      instructions = '',
      temperature = 0.7
    } = options;
    
    let prompt = this.systemPrompt + '\n\n';
    
    // Add conversation history if available
    if (conversationHistory.length > 0) {
      prompt += 'Previous conversation:\n';
      conversationHistory.forEach(msg => {
        prompt += `${msg.role}: ${msg.content}\n`;
      });
      prompt += '\n';
    }
    
    // Add context
    prompt += 'Relevant information:\n';
    prompt += '```\n';
    prompt += context.text;
    prompt += '\n```\n\n';
    
    // Add instructions
    if (instructions) {
      prompt += `Additional instructions: ${instructions}\n\n`;
    }
    
    // Add query
    prompt += `Question: ${query}\n\n`;
    prompt += 'Answer based on the provided information. ';
    
    if (this.includeCitations) {
      prompt += 'Cite relevant sections when appropriate. ';
    }
    
    prompt += `Use ${this.format} formatting.\n\nAnswer:`;
    
    return {
      prompt,
      options: {
        temperature,
        maxTokens: 2000
      }
    };
  }

  getDefaultSystemPrompt() {
    return `You are a helpful AI assistant with access to relevant information. 
Your task is to answer questions based on the provided context.

Guidelines:
1. Base your answer strictly on the provided information
2. If the information doesn't contain the answer, say so
3. Keep answers concise but comprehensive
4. Use markdown formatting for readability
5. Cite relevant sections when referring to specific information
6. If asked to summarize, extract key points
7. For comparisons, highlight differences and similarities
8. For explanations, break down complex concepts`;
  }
}
```

### Streaming Response Integration

```javascript
class RAGResponseStreamer {
  constructor(aiService, ragEngine) {
    this.aiService = aiService;
    this.ragEngine = ragEngine;
  }

  /**
   * Stream RAG-enhanced response
   */
  async *streamResponse(query, options = {}) {
    const {
      context = {},
      conversationHistory = [],
      streaming = true
    } = options;
    
    // Step 1: Retrieve relevant context
    const retrieved = await this.ragEngine.retrieve(query, context);
    
    // Step 2: Build context window
    const contextWindow = this.contextBuilder.buildContext(query, retrieved);
    
    // Step 3: Build prompt
    const { prompt, options: aiOptions } = this.promptBuilder.buildPrompt(
      query,
      contextWindow,
      { conversationHistory }
    );
    
    // Step 4: Stream response from AI
    if (streaming) {
      const stream = await this.aiService.promptStreaming(prompt, aiOptions);
      
      for await (const chunk of stream) {
        yield {
          type: 'text',
          content: chunk,
          context: {
            retrievedCount: retrieved.length,
            tokenCount: contextWindow.tokenCount
          }
        };
      }
      
      // Final metadata
      yield {
        type: 'metadata',
        content: {
          sources: retrieved.map(r => r.metadata),
          contextStats: {
            chunksUsed: contextWindow.chunkCount,
            tokensUsed: contextWindow.tokenCount
          }
        }
      };
    } else {
      // Non-streaming response
      const response = await this.aiService.prompt(prompt, aiOptions);
      
      yield {
        type: 'complete',
        content: response,
        context: {
          retrievedCount: retrieved.length,
          sources: retrieved.map(r => r.metadata),
          contextStats: {
            chunksUsed: contextWindow.chunkCount,
            tokensUsed: contextWindow.tokenCount
          }
        }
      };
    }
  }
}
```

## Error Handling and Recovery

### Graceful Degradation

```javascript
class GracefulRAG {
  constructor(primaryEngine, fallbackEngines = []) {
    this.primary = primaryEngine;
    this.fallbacks = fallbackEngines;
    this.metrics = new PerformanceMetrics();
  }

  async retrieve(query, context, options = {}) {
    try {
      // Try primary engine
      const startTime = performance.now();
      const results = await this.primary.retrieve(query, context, options);
      const duration = performance.now() - startTime;
      
      this.metrics.recordSuccess('primary', duration);
      
      if (results.length > 0) {
        return results;
      }
      
      // Primary returned no results, try fallbacks
      return this.tryFallbacks(query, context, options);
      
    } catch (error) {
      console.error('Primary RAG engine failed:', error);
      this.metrics.recordFailure('primary', error);
      
      // Fall back to simpler methods
      return this.fallbackToBasicSearch(query, context, options);
    }
  }

  async tryFallbacks(query, context, options) {
    for (const fallback of this.fallbacks) {
      try {
        const results = await fallback.retrieve(query, context, options);
        if (results.length > 0) {
          this.metrics.recordFallback(fallback.name, results.length);
          return results;
        }
      } catch (error) {
        console.warn(`Fallback ${fallback.name} failed:`, error);
      }
    }
    
    // All fallbacks failed or returned no results
    return [];
  }

  fallbackToBasicSearch(query, context, options) {
    // Simple keyword matching as last resort
    const keywords = query.toLowerCase().split(/\W+/).filter(k => k.length > 3);
    
    const results = context.documents
      ?.filter(doc => {
        const docText = doc.text.toLowerCase();
        return keywords.some(keyword => docText.includes(keyword));
      })
      .map(doc => ({
        text: doc.text,
        score: 0.1, // Low confidence score
        metadata: doc.metadata
      })) || [];
    
    return results.slice(0, options.limit || 5);
  }
}
```

## Monitoring and Metrics

### Performance Monitoring

```javascript
class RAGMetrics {
  constructor() {
    this.metrics = {
      retrieval: {
        count: 0,
        totalTime: 0,
        successes: 0,
        failures: 0
      },
      indexing: {
        documents: 0,
        chunks: 0,
        totalTime: 0
      },
      cache: {
        hits: 0,
        misses: 0,
        hitRate: 0
      }
    };
  }

  recordRetrieval(startTime, success = true, resultCount = 0) {
    const duration = performance.now() - startTime;
    
    this.metrics.retrieval.count++;
    this.metrics.retrieval.totalTime += duration;
    
    if (success) {
      this.metrics.retrieval.successes++;
      this.metrics.retrieval.averageResults = 
        ((this.metrics.retrieval.averageResults || 0) * 
         (this.metrics.retrieval.successes - 1) + resultCount) / 
        this.metrics.retrieval.successes;
    } else {
      this.metrics.retrieval.failures++;
    }
    
    this.metrics.retrieval.averageTime = 
      this.metrics.retrieval.totalTime / this.metrics.retrieval.count;
  }

  getStats() {
    return {
      ...this.metrics,
      retrieval: {
        ...this.metrics.retrieval,
        successRate: this.metrics.retrieval.successes / 
                    this.metrics.retrieval.count * 100
      },
      cache: {
        ...this.metrics.cache,
        hitRate: this.metrics.cache.hits / 
                (this.metrics.cache.hits + this.metrics.cache.misses) * 100
      }
    };
  }

  export() {
    return {
      timestamp: Date.now(),
      metrics: this.getStats(),
      userAgent: navigator.userAgent,
      chromeVersion: this.getChromeVersion()
    };
  }
}
```

## Testing

### Unit Tests

```javascript
describe('RAG Engine', () => {
  let ragEngine;
  let vectorizer;
  
  beforeEach(() => {
    vectorizer = new TFIDFVectorizer();
    ragEngine = new RAGEngine({ vectorizer });
  });
  
  test('indexes and retrieves documents', async () => {
    const document = 'This is a test document about artificial intelligence.';
    await ragEngine.indexDocument(document, { source: 'test' });
    
    const results = await ragEngine.search('artificial intelligence');
    
    expect(results).toHaveLength(1);
    expect(results[0].text).toContain('artificial intelligence');
    expect(results[0].score).toBeGreaterThan(0.5);
  });
  
  test('handles empty queries', async () => {
    await expect(ragEngine.search('')).rejects.toThrow();
  });
  
  test('respects result limit', async () => {
    // Add multiple documents
    for (let i = 0; i < 20; i++) {
      await ragEngine.indexDocument(`Document ${i} about topic`, { id: i });
    }
    
    const results = await ragEngine.search('topic', { limit: 5 });
    
    expect(results).toHaveLength(5);
  });
  
  test('applies metadata filters', async () => {
    await ragEngine.indexDocument('Doc A', { category: 'science' });
    await ragEngine.indexDocument('Doc B', { category: 'history' });
    
    const results = await ragEngine.search('doc', { 
      filters: { category: 'science' }
    });
    
    expect(results).toHaveLength(1);
    expect(results[0].metadata.category).toBe('science');
  });
});
```

### Integration Tests

```javascript
describe('RAG Integration', () => {
  test('full pipeline integration', async () => {
    // Setup
    const document = 'Machine learning is a subset of artificial intelligence.';
    const query = 'What is machine learning?';
    
    // Execute pipeline
    const chunks = chunker.chunkText(document);
    const vectors = vectorizer.fitTransform(chunks.map(c => c.text));
    const index = new VectorIndex();
    await index.addDocument(document);
    
    const results = await index.search(query);
    const context = contextBuilder.buildContext(query, results);
    const prompt = promptBuilder.buildPrompt(query, context);
    
    // Verify
    expect(chunks).toHaveLength(1);
    expect(vectors.vectors).toHaveLength(1);
    expect(results).toHaveLength(1);
    expect(context.text).toContain('machine learning');
    expect(prompt.prompt).toContain(query);
  });
  
  test('performance under load', async () => {
    const startTime = performance.now();
    
    // Index 100 documents
    for (let i = 0; i < 100; i++) {
      await ragEngine.indexDocument(`Document ${i}: ${'word '.repeat(100)}`);
    }
    
    // Search 10 times
    for (let i = 0; i < 10; i++) {
      await ragEngine.search(`query ${i}`);
    }
    
    const totalTime = performance.now() - startTime;
    
    // Should complete within reasonable time
    expect(totalTime).toBeLessThan(10000); // 10 seconds
  });
});
```

## Future Improvements

### Planned Enhancements

1. **Embedding-based Retrieval**: Integrate Chrome AI embedding API
2. **Cross-encoder Reranking**: Improve result quality
3. **Query Expansion**: Generate alternative query formulations
4. **Multi-modal RAG**: Include images and audio in retrieval
5. **Federated Search**: Search across multiple indexed sources
6. **Personalization**: Learn user preferences over time
7. **Incremental Indexing**: Update index without full rebuild
8. **Compression**: Better storage compression algorithms
9. **Parallel Processing**: Web Workers for CPU-intensive tasks
10. **Quality Metrics**: Automatic evaluation of retrieval quality

### Research Directions

- **Sparse vs Dense Retrieval**: Hybrid approaches
- **Cross-lingual Retrieval**: Multi-language support
- **Temporal Awareness**: Time-sensitive information retrieval
- **Fact Verification**: Cross-reference multiple sources
- **Explanation Generation**: Why certain results were retrieved

---

**Key Takeaways**:

1. WriteBee's RAG engine is entirely client-side for privacy
2. Uses TF-IDF for lightweight, effective vectorization
3. Implements hybrid scoring (semantic + keyword)
4. Includes sophisticated chunking and context management
5. Features graceful degradation and error recovery
6. Monitors performance for continuous improvement

The engine balances accuracy, performance, and privacy while providing powerful retrieval capabilities for on-device AI assistance.