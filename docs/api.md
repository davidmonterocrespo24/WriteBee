# 🔌 API do WriteBee

Referência da API interna do WriteBee para desenvolvedores.

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Módulo AI](#módulo-ai)
- [Módulo RAG](#módulo-rag)
- [Módulo Storage](#módulo-storage)
- [Event Bus](#event-bus)
- [UI Components](#ui-components)
- [Integrações](#integrações)

## 🎯 Visão Geral

A API do WriteBee é organizada em módulos independentes que podem ser importados e usados em seus próprios projetos ou extensões.

### Importando Módulos
```javascript
// Em módulos do WriteBee
import ai from './modules/ai.js';
import rag from './modules/ragEngine.js';
import storage from './modules/storage.js';

// Em projetos externos (se distribuído como library)
import { WriteBee } from 'writebee-sdk';
```

### Inicialização
```javascript
// Inicialização básica
await WriteBee.init({
  apiKey: 'sua-chave', // Para versões futuras
  language: 'pt',
  theme: 'auto'
});
```

## 🤖 Módulo AI

### AI.processText()
```javascript
/**
 * Processa texto usando IA local
 * @param {string} text - Texto para processar
 * @param {Object} options - Opções de processamento
 * @returns {Promise<string>} Texto processado
 */
const result = await ai.processText(text, {
  action: 'summarize', // summarize, translate, rewrite, explain, expand
  language: 'pt', // Para tradução
  style: 'professional', // Para reescrita
  length: 'medium' // Para resumo/expansão
});
```

### Métodos Específicos

#### ai.summarize()
```javascript
/**
 * Resume texto
 * @param {string} text - Texto para resumir
 * @param {Object} [options] - Opções
 * @param {string} [options.length='medium'] - 'short', 'medium', 'detailed'
 * @param {boolean} [options.bulletPoints=false] - Retornar em tópicos
 * @returns {Promise<string>} Resumo
 */
const summary = await ai.summarize(longText, {
  length: 'short',
  bulletPoints: true
});
```

#### ai.translate()
```javascript
/**
 * Traduz texto
 * @param {string} text - Texto para traduzir
 * @param {Object} options - Opções
 * @param {string} options.to - Idioma de destino (en, es, fr, etc.)
 * @param {string} [options.from] - Idioma de origem (auto-detect se não especificado)
 * @returns {Promise<string>} Texto traduzido
 */
const translation = await ai.translate(text, {
  to: 'es',
  from: 'pt'
});
```

#### ai.rewrite()
```javascript
/**
 * Reescreve texto
 * @param {string} text - Texto para reescrever
 * @param {Object} options - Opções
 * @param {string} [options.style='professional'] - 'casual', 'professional', 'formal', 'creative'
 * @param {string} [options.tone='neutral'] - 'friendly', 'neutral', 'authoritative'
 * @returns {Promise<string>} Texto reescrito
 */
const rewritten = await ai.rewrite(text, {
  style: 'formal',
  tone: 'authoritative'
});
```

#### ai.explain()
```javascript
/**
 * Explica conceito ou texto
 * @param {string} text - Texto para explicar
 * @param {Object} [options] - Opções
 * @param {string} [options.level='intermediate'] - 'basic', 'intermediate', 'advanced'
 * @param {boolean} [options.withExamples=true] - Incluir exemplos
 * @returns {Promise<string>} Explicação
 */
const explanation = await ai.explain(complexText, {
  level: 'basic',
  withExamples: true
});
```

#### ai.checkGrammar()
```javascript
/**
 * Verifica gramática e ortografia
 * @param {string} text - Texto para verificar
 * @returns {Promise<GrammarResult>} Resultados da verificação
 */
const result = await ai.checkGrammar(text);

// Estrutura do resultado
result = {
  original: 'Texto original',
  corrected: 'Texto corrigido',
  errors: [
    {
      type: 'spelling', // spelling, grammar, punctuation, style
      original: 'errado',
      correction: 'correto',
      explanation: 'Explicação do erro',
      start: 10, // Posição inicial no texto
      end: 16    // Posição final
    }
  ],
  stats: {
    totalErrors: 5,
    byType: { spelling: 3, grammar: 2 }
  }
};
```

#### ai.chat()
```javascript
/**
 * Conversa com IA
 * @param {string} message - Mensagem do usuário
 * @param {Object} [options] - Opções
 * @param {string} [options.context] - Contexto adicional
 * @param {ChatMessage[]} [options.history] - Histórico da conversa
 * @returns {Promise<ChatResponse>} Resposta da IA
 */
const response = await ai.chat('Qual é o capital do Brasil?', {
  context: 'Geografia da América do Sul',
  history: previousMessages
});

// Estruturas de chat
type ChatMessage = {
  role: 'user' | 'assistant' | 'system';
  content: string;
  timestamp: Date;
};

type ChatResponse = {
  message: string;
  contextUsed?: string[]; // Chunks de contexto usados (para RAG)
  tokens: number;
};
```

## 🧠 Módulo RAG

### RAGEngine

#### new RAGEngine()
```javascript
/**
 * Cria uma nova instância do motor RAG
 * @param {Object} [config] - Configuração
 * @param {number} [config.chunkSize=1000] - Tamanho dos chunks
 * @param {number} [config.chunkOverlap=200] - Overlap entre chunks
 * @param {string} [config.separator='\n\n'] - Separador para divisão
 */
const rag = new RAGEngine({
  chunkSize: 1000,
  chunkOverlap: 200
});
```

#### rag.addDocument()
```javascript
/**
 * Adiciona documento ao índice
 * @param {string|Document} document - Documento ou texto
 * @param {Object} [metadata] - Metadados do documento
 * @returns {Promise<void>}
 */
await rag.addDocument(text, {
  title: 'Título do Documento',
  source: 'https://exemplo.com',
  author: 'Autor',
  timestamp: new Date()
});

// Ou com objeto Document
await rag.addDocument({
  content: text,
  metadata: { title: '...', source: '...' }
});
```

#### rag.query()
```javascript
/**
 * Consulta o índice RAG
 * @param {string} query - Consulta/pesquisa
 * @param {Object} [options] - Opções
 * @param {number} [options.k=3] - Número de resultados
 * @param {number} [options.threshold=0.7] - Limite de similaridade
 * @param {boolean} [options.includeContext=true] - Incluir contexto na resposta
 * @returns {Promise<RAGResult>} Resultados
 */
const results = await rag.query('O que é inteligência artificial?', {
  k: 5,
  threshold: 0.8
});

// Estrutura do resultado
results = {
  query: 'Consulta original',
  documents: [
    {
      content: 'Texto do chunk relevante',
      metadata: { /* metadados */ },
      score: 0.92, // Score de similaridade
      position: { start: 100, end: 200 } // Posição no documento original
    }
  ],
  answer: 'Resposta gerada com contexto', // Se includeContext=true
  stats: {
    totalDocuments: 10,
    documentsConsidered: 8,
    processingTime: 150 // ms
  }
};
```

#### rag.clear()
```javascript
/**
 * Limpa o índice
 * @returns {Promise<void>}
 */
await rag.clear();
```

#### rag.getStats()
```javascript
/**
 * Obtém estatísticas do índice
 * @returns {RAGStats}
 */
const stats = rag.getStats();

stats = {
  totalDocuments: 15,
  totalChunks: 245,
  totalTokens: 125000,
  memoryUsage: '45MB',
  averageChunkSize: 510
};
```

## 💾 Módulo Storage

### storage.set()
```javascript
/**
 * Armazena dados
 * @param {string} key - Chave
 * @param {any} value - Valor (será serializado como JSON)
 * @returns {Promise<void>}
 */
await storage.set('userSettings', {
  language: 'pt',
  theme: 'dark',
  autoSave: true
});
```

### storage.get()
```javascript
/**
 * Obtém dados
 * @param {string|string[]} key - Chave ou array de chaves
 * @returns {Promise<any>} Dados
 */
const settings = await storage.get('userSettings');
// Ou múltiplas chaves
const data = await storage.get(['userSettings', 'chatHistory']);
```

### storage.remove()
```javascript
/**
 * Remove dados
 * @param {string|string[]} key - Chave ou array de chaves
 * @returns {Promise<void>}
 */
await storage.remove('chatHistory');
// Ou múltiplas chaves
await storage.remove(['tempData', 'cache']);
```

### storage.clear()
```javascript
/**
 * Limpa todos os dados
 * @returns {Promise<void>}
 */
await storage.clear();
```

### storage.keys()
```javascript
/**
 * Lista todas as chaves
 * @returns {Promise<string[]>} Chaves
 */
const keys = await storage.keys();
// ['userSettings', 'chatHistory', 'promptLibrary', ...]
```

## 📡 Event Bus

### events.on()
```javascript
/**
 * Registra listener para evento
 * @param {string} event - Nome do evento
 * @param {Function} callback - Callback
 * @returns {Function} Função para remover listener
 */
const removeListener = events.on('text-selected', (text) => {
  console.log('Texto selecionado:', text);
});

// Remover posteriormente
removeListener();
```

### events.off()
```javascript
/**
 * Remove listener
 * @param {string} event - Nome do evento
 * @param {Function} callback - Callback original
 */
events.off('text-selected', callback);
```

### events.emit()
```javascript
/**
 * Dispara evento
 * @param {string} event - Nome do evento
 * @param {any} data - Dados do evento
 */
events.emit('action-completed', {
  action: 'summarize',
  text: 'Texto original',
  result: 'Resumo gerado',
  duration: 1250 // ms
});
```

### events.once()
```javascript
/**
 * Registra listener que executa apenas uma vez
 * @param {string} event - Nome do evento
 * @param {Function} callback - Callback
 */
events.once('initialized', () => {
  console.log('WriteBee inicializado!');
});
```

### Eventos Disponíveis

#### Eventos de UI
- `text-selected` - Texto selecionado pelo usuário
- `context-menu-open` - Menu de contexto aberto
- `floating-toolbar-show` - Barra de ferramentas mostrada
- `side-panel-open` - Painel lateral aberto

#### Eventos de Ação
- `action-triggered` - Ação iniciada (summarize, translate, etc.)
- `action-completed` - Ação completada
- `action-error` - Erro em ação

#### Eventos de Sistema
- `initialized` - WriteBee inicializado
- `module-loaded` - Módulo carregado
- `storage-changed` - Dados de storage alterados

## 🎨 UI Components

### FloatingToolbar
```javascript
/**
 * Barra de ferramentas flutuante
 * @param {Object} config - Configuração
 * @param {string[]} config.actions - Ações disponíveis
 * @param {HTMLElement} [config.parent] - Elemento pai
 */
const toolbar = new FloatingToolbar({
  actions: ['summarize', 'translate', 'rewrite'],
  parent: document.body
});

// Métodos
toolbar.showAt(x, y); // Mostra em coordenadas
toolbar.hide();
toolbar.updateActions(['new-action']);

// Eventos
toolbar.on('action-click', (action) => {
  console.log('Ação clicada:', action);
});
```

### ContextMenu
```javascript
/**
 * Menu de contexto personalizado
 */
const menu = new ContextMenu();

// Adicionar itens
menu.addItem({
  id: 'summarize',
  label: 'Resumir',
  icon: '📝',
  action: () => ai.summarize(selectedText)
});

menu.addSeparator();

menu.addItem({
  id: 'translate',
  label: 'Traduzir',
  submenu: [
    { label: 'Inglês', action: () => ai.translate(selectedText, { to: 'en' }) },
    { label: 'Espanhol', action: () => ai.translate(selectedText, { to: 'es' }) }
  ]
});

// Mostrar menu
menu.showAt(event.clientX, event.clientY);
```

### Notification
```javascript
/**
 * Sistema de notificações
 */
const notification = new Notification({
  type: 'success', // success, error, info, warning
  title: 'Processamento completo',
  message: 'Texto resumido com sucesso',
  duration: 3000, // ms (0 = não fecha automaticamente)
  position: 'bottom-right' // top-left, top-right, bottom-left, bottom-right
});

notification.show();

// Métodos
notification.update({ message: 'Novo mensagem' });
notification.hide();
```

## 🔗 Integrações

### Gmail Integration
```javascript
const gmail = new GmailIntegration();

// Verificar se está no Gmail
if (gmail.isAvailable()) {
  // Adicionar botão ao compositor
  gmail.addComposerButton({
    onClick: async () => {
      const emailText = gmail.getDraftText();
      const generated = await ai.rewrite(emailText, { style: 'professional' });
      gmail.insertText(generated);
    }
  });
  
  // Adicionar ações ao email lido
  gmail.addReaderActions({
    onSummarize: (emailText) => ai.summarize(emailText),
    onReply: (emailText) => ai.chat(`Responda este email: ${emailText}`)
  });
}
```

### YouTube Integration
```javascript
const youtube = new YouTubeIntegration();

// Verificar se está no YouTube
if (youtube.isAvailable()) {
  // Adicionar painel de resumo
  youtube.addSummaryPanel({
    onGenerate: async (videoId) => {
      const transcript = await youtube.getTranscript(videoId);
      return ai.summarize(transcript);
    },
    position: 'right' // left, right, below
  });
  
  // Adicionar botões de ação
  youtube.addActionButtons([
    {
      label: 'Resumir vídeo',
      icon: '📝',
      action: (videoId) => youtube.summarizeVideo(videoId)
    }
  ]);
}
```

### PDF Integration
```javascript
const pdf = new PDFIntegration();

// Processar PDF
const result = await pdf.process(file, {
  extractText: true,
  extractImages: false,
  ocr: true // Usar OCR se necessário
});

// Estrutura do resultado
result = {
  pages: [
    {
      number: 1,
      text: 'Texto extraído',
      images: [], // Array de imagens base64
      dimensions: { width: 612, height: 792 } // pontos
    }
  ],
  metadata: {
    title: 'Título do PDF',
    author: 'Autor',
    pageCount: 10,
    fileSize: 1024000 // bytes
  }
};

// Chat com PDF
const chat = pdf.createChat(result);
const answer = await chat.query('Qual é o assunto principal?');
```

## 🧪 Testando a API

### Mock para Desenvolvimento
```javascript
// Em ambiente de teste
import { createMockAI } from './mocks/ai.js';

const mockAI = createMockAI({
  summarize: (text) => `Resumo mock: ${text.substring(0, 50)}...`,
  translate: (text, options) => `Tradução mock para ${options.to}`,
  // ... outros métodos
});

// Usar mock no lugar do real
const ai = process.env.NODE_ENV === 'test' ? mockAI : realAI;
```

### Exemplo de Uso Completo
```javascript
import { WriteBee } from 'writebee-sdk';

async function exemploCompleto() {
  // Inicializar
  await WriteBee.init({
    language: 'pt',
    autoLoadModules: true
  });
  
  // Processar texto
  const texto = 'Texto longo para processar...';
  
  const resumo = await WriteBee.ai.summarize(texto, {
    length: 'medium',
    bulletPoints: true
  });
  
  const traducao = await WriteBee.ai.translate(resumo, {
    to: 'en'
  });
  
  // Usar RAG
  await WriteBee.rag.addDocument(documentoLongo);
  const resposta = await WriteBee.rag.query('Pergunta sobre o documento');
  
  // Salvar resultados
  await WriteBee.storage.set('ultimoProcessamento', {
    original: texto,
    resumo,
    traducao,
    resposta,
    timestamp: new Date()
  });
  
  // Notificar usuário
  WriteBee.ui.notification.success('Processamento completo!');
  
  return { resumo, traducao, resposta };
}
```

## ⚠️ Limitações e Considerações

### Quotas e Limites
- **Texto máximo por requisição**: 50,000 caracteres
- **Chunks RAG máximos**: 1,000 por documento
- **Storage máximo**: 10MB
- **Tempo de processamento**: Varia por tamanho do texto

### Performance
- Primeira chamada pode ser mais lenta (carregamento de modelos)
- Textos muito longos são processados em chunks
- Use `ai.processText()` para operações em lote

### Compatibilidade
- Requer Chrome 138+
- APIs de IA podem não estar disponíveis em todos os dispositivos
- Algumas funcionalidades requerem permissões específicas

## 🔧 Debugging

### Logging
```javascript
// Habilitar logging detalhado
WriteBee.setLogLevel('debug'); // 'error', 'warn', 'info', 'debug'

// Log personalizado
WriteBee.logger.debug('Processando texto', { length: text.length });

// Verificar status
const status = WriteBee.getStatus();
// { initialized: true, modulesLoaded: 5, memoryUsage: '45MB' }
```

### Error Handling
```javascript
try {
  const result = await WriteBee.ai.summarize(text);
} catch (error) {
  if (error.code === 'TEXT_TOO_LONG') {
    // Processar em chunks
    const chunks = splitText(text, 10000);
    const results = await Promise.all(chunks.map(chunk => 
      WriteBee.ai.summarize(chunk)
    ));
    return combineResults(results);
  } else if (error.code === 'API_UNAVAILABLE') {
    // Fallback para processamento local simples
    return fallbackSummarize(text);
  } else {
    throw error;
  }
}
```

---

<div align="center">

**🔌 API completa para integração e extensão do WriteBee**

*Para mais exemplos, consulte a documentação de desenvolvimento*

[Voltar para Documentação →](../docs/README.md)

</div>