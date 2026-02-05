# 🏗️ Arquitetura Técnica

Entenda como o WriteBee é construído por dentro.

## 📋 Visão Geral da Arquitetura

WriteBee é uma extensão Chrome (Manifest V3) que utiliza APIs modernas do Chrome para fornecer capacidades de IA local. A arquitetura é projetada para ser modular, eficiente e 100% local.

<div align="center">
  <img src="../imagenes/architecture_diagram.png" alt="Diagrama de Arquitetura" width="800"/>
  <br/>
  <em>Arquitetura geral do WriteBee</em>
</div>

## 🏛️ Componentes Principais

### 1. Service Worker (`background.js`)
**Responsabilidade**: Gerenciamento de ciclo de vida, comunicação entre componentes
```javascript
// Exemplo de estrutura
chrome.runtime.onInstalled.addListener(() => {
  // Inicialização
});

chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  // Roteamento de mensagens
});
```

### 2. Content Script (`content.js`)
**Responsabilidade**: Injeção em páginas web, detecção de conteúdo
- Injeta módulos necessários baseado na URL
- Gerencia barra de ferramentas flutuante
- Coordena comunicação com painel lateral

### 3. Painel Lateral (`side_panel.html/js`)
**Responsabilidade**: Interface principal do usuário
- Chat principal com IA
- Histórico de conversas
- Configurações e biblioteca de prompts

### 4. Módulos de Funcionalidade (`modules/`)
**Responsabilidade**: Funcionalidades específicas
- `ai.js` - Núcleo de processamento de IA
- `ragEngine.js` - Motor RAG local
- `gmail.js` - Integração com Gmail
- `youtube.js` - Integração com YouTube
- ... (30+ módulos especializados)

## 🔄 Fluxo de Dados

### Processamento de Texto
```
Usuário seleciona texto
    ↓
Menu de contexto/Barra flutuante
    ↓
Content Script captura texto
    ↓
Módulo AI processa localmente
    ↓
Resultado mostra em notificação/painel
```

### Chat com Páginas Web
```
Usuário abre painel lateral
    ↓
Content Script indexa página
    ↓
RAG Engine processa conteúdo
    ↓
Usuário faz pergunta
    ↓
RAG encontra contexto relevante
    ↓
AI gera resposta com contexto
```

## 🧠 Núcleo de IA

### Chrome AI API
WriteBee utiliza as APIs nativas de IA do Chrome:

```javascript
// Exemplo de uso da API
const session = await chrome.ai.create(
  'languageModel',
  { systemPrompt: 'You are a helpful assistant' }
);

const response = await session.prompt(userInput);
```

### Modelos Suportados
- **Language Model**: Processamento de texto
- **Proofreader**: Verificação gramatical
- **Translator**: Tradução entre idiomas
- **Multimodal**: Processamento de imagem/áudio

### Processamento Local
- **Sem chamadas de rede**: Tudo no dispositivo
- **Otimizado para CPU/GPU**: Usa hardware disponível
- **Cache inteligente**: Modelos mantidos em memória

## 🗃️ Motor RAG Local

### Arquitetura do RAG
```
Conteúdo da Página
        ↓
Divisão em Chunks
        ↓
Vetorização (TF-IDF)
        ↓
Índice de Similaridade
        ↓
Recuperação por Query
        ↓
Geração com Contexto
```

### Implementação
```javascript
class RAGEngine {
  constructor() {
    this.documents = [];
    this.vectorizer = new TFIDFVectorizer();
    this.index = new SimilarityIndex();
  }
  
  async addDocument(text) {
    const chunks = this.chunkText(text);
    const vectors = this.vectorizer.vectorize(chunks);
    this.index.add(vectors, chunks);
  }
  
  async query(question, k = 3) {
    const queryVector = this.vectorizer.vectorize([question]);
    const results = this.index.search(queryVector, k);
    return this.formatContext(results);
  }
}
```

### TF-IDF Vectorization
- **Term Frequency**: Frequência do termo no documento
- **Inverse Document Frequency**: Raridade do termo
- **Cosine Similarity**: Medida de similaridade entre vetores

## 🗂️ Sistema de Módulos

### Estrutura de Módulo
```javascript
// modules/exemplo.js
export default {
  name: 'exemplo',
  
  // Configuração
  config: {
    matches: ['*://*.exemplo.com/*'],
    runAt: 'document_idle'
  },
  
  // Inicialização
  init() {
    // Setup do módulo
  },
  
  // Funcionalidades
  actions: {
    processar() {
      // Lógica específica
    }
  }
};
```

### Carregamento Dinâmico
```javascript
// content.js - Carregamento de módulos
const loadModulesForUrl = (url) => {
  const modules = [];
  
  if (url.includes('mail.google.com')) {
    modules.push(import('./modules/gmail.js'));
  }
  
  if (url.includes('youtube.com')) {
    modules.push(import('./modules/youtube.js'));
  }
  
  return Promise.all(modules);
};
```

## 💾 Armazenamento

### chrome.storage.local
```javascript
// Exemplo de uso
await chrome.storage.local.set({
  'chatHistory': messages,
  'userSettings': settings
});

const data = await chrome.storage.local.get([
  'chatHistory',
  'userSettings'
]);
```

### Estrutura de Dados
```json
{
  "chatHistory": {
    "timestamp": "2024-01-15T10:30:00Z",
    "pageUrl": "https://exemplo.com",
    "messages": [...]
  },
  "promptLibrary": {
    "categorias": {
      "escrita": [...],
      "analise": [...]
    }
  },
  "userPreferences": {
    "idioma": "pt",
    "tema": "escuro",
    "historicoAtivo": true
  }
}
```

### Limites e Otimização
- **Quota**: 10MB por extensão
- **Compressão**: Texto armazenado como string
- **Limpeza**: Histórico antigo removido automaticamente

## 🔗 Comunicação entre Componentes

### Message Passing
```javascript
// Content Script → Background
chrome.runtime.sendMessage({
  type: 'processText',
  data: { text: selectedText, action: 'summarize' }
});

// Background → Content Script
chrome.tabs.sendMessage(tabId, {
  type: 'showResult',
  data: { result: processedText }
});

// Content Script ↔ Side Panel
chrome.runtime.connect({ name: 'sidePanel' });
```

### Eventos
```javascript
// Sistema de eventos interno
const EventBus = {
  events: {},
  
  on(event, callback) {
    if (!this.events[event]) this.events[event] = [];
    this.events[event].push(callback);
  },
  
  emit(event, data) {
    (this.events[event] || []).forEach(callback => callback(data));
  }
};
```

## 🎨 Sistema de UI

### Componentes Reutilizáveis
```javascript
// Sistema de componentes
class UIComponent {
  constructor(config) {
    this.element = this.create(config);
  }
  
  create(config) {
    // Cria elemento DOM
  }
  
  show() {
    this.element.style.display = 'block';
  }
  
  hide() {
    this.element.style.display = 'none';
  }
}

// Exemplo: Barra de ferramentas flutuante
class FloatingToolbar extends UIComponent {
  constructor() {
    super({
      className: 'writebee-floating-toolbar',
      actions: ['summarize', 'translate', 'rewrite']
    });
  }
}
```

### Estilização
```css
/* Sistema de design tokens */
:root {
  --writebee-primary: #4f46e5;
  --writebee-secondary: #7c3aed;
  --writebee-background: #ffffff;
  --writebee-text: #1f2937;
  
  /* Tema escuro */
  @media (prefers-color-scheme: dark) {
    --writebee-background: #1f2937;
    --writebee-text: #f9fafb;
  }
}

/* Componentes estilizados */
.writebee-floating-toolbar {
  background: var(--writebee-background);
  color: var(--writebee-text);
  border: 1px solid var(--writebee-primary);
}
```

## ⚡ Otimização de Performance

### Lazy Loading
```javascript
// Carregamento sob demanda
const loadHeavyModule = async () => {
  if (!this.heavyModule) {
    this.heavyModule = await import('./modules/heavyModule.js');
  }
  return this.heavyModule;
};
```

### Cache em Memória
```javascript
class MemoryCache {
  constructor(maxSize = 100) {
    this.cache = new Map();
    this.maxSize = maxSize;
  }
  
  get(key) {
    const item = this.cache.get(key);
    if (item) {
      // Move para frente (LRU)
      this.cache.delete(key);
      this.cache.set(key, item);
    }
    return item;
  }
  
  set(key, value) {
    if (this.cache.size >= this.maxSize) {
      // Remove o mais antigo
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    this.cache.set(key, value);
  }
}
```

### Processamento Assíncrono
```javascript
// Não bloqueia a UI
async processLargeText(text) {
  const chunks = this.splitText(text, 1000);
  const results = [];
  
  for (const chunk of chunks) {
    // Processa em paralelo
    results.push(this.processChunk(chunk));
    
    // Yield para UI
    if (chunks.indexOf(chunk) % 5 === 0) {
      await new Promise(resolve => setTimeout(resolve, 0));
    }
  }
  
  return Promise.all(results);
}
```

## 🔒 Segurança

### Sandbox do Chrome
- **Isolamento**: Cada extensão roda em sandbox separado
- **Permissões**: Apenas permissões necessárias solicitadas
- **Content Security Policy**: Restringe fontes de script

### Validação de Entrada
```javascript
function sanitizeInput(input) {
  // Remove scripts potencialmente perigosos
  return input
    .replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '')
    .trim();
}
```

### Comunicação Segura
- **Message Validation**: Verifica origem e formato
- **No External Calls**: Sem chamadas para servidores externos
- **Local Storage Encryption**: Dados sensíveis criptografados

## 🧪 Testes

### Estrutura de Testes
```
tests/
├── unit/           # Testes unitários
│   ├── ai.test.js
│   ├── rag.test.js
│   └── ...
├── integration/    # Testes de integração
│   ├── gmail.test.js
│   └── ...
└── e2e/           # Testes end-to-end
    └── workflow.test.js
```

### Exemplo de Teste
```javascript
describe('AI Module', () => {
  beforeEach(() => {
    // Mock Chrome API
    global.chrome = {
      ai: {
        create: jest.fn().mockResolvedValue({
          prompt: jest.fn().mockResolvedValue('Mock response')
        })
      }
    };
  });
  
  test('summarizes text correctly', async () => {
    const ai = new AIModule();
    const result = await ai.summarize('Long text here...');
    expect(result).toBe('Mock response');
    expect(chrome.ai.create).toHaveBeenCalled();
  });
});
```

## 📦 Build e Deploy

### Scripts de Build
```json
{
  "scripts": {
    "dev": "webpack --mode development --watch",
    "build": "webpack --mode production",
    "lint": "eslint .",
    "test": "jest",
    "package": "zip -r writebee.zip . -x '*.git*' 'node_modules/*'"
  }
}
```

### Otimização de Produção
- **Minificação**: JavaScript e CSS minificados
- **Tree Shaking**: Remove código não utilizado
- **Code Splitting**: Carrega apenas o necessário
- **Source Maps**: Para debugging em produção

## 🔮 Arquitetura Futura

### Melhorias Planejadas
1. **Web Workers**: Processamento em background
2. **IndexedDB**: Armazenamento mais eficiente
3. **Service Worker Cache**: Offline melhorado
4. **WASM Modules**: Performance crítica em WebAssembly

### Escalabilidade
- **Plugin System**: Extensibilidade por terceiros
- **Micro-frontends**: Componentes UI independentes
- **Configuração Dinâmica**: Atualização sem reinstalação

---

<div align="center">

**🏗️ WriteBee: Arquitetura moderna para IA local**

*Documentação técnica para desenvolvedores*

[Próximo: Guia de Desenvolvimento →](desenvolvimento.md)

</div>