# 💻 Guia de Desenvolvimento

Guia completo para desenvolvedores que querem contribuir ou entender o código do WriteBee.

## 📋 Índice

- [Configuração do Ambiente](#configuração-do-ambiente)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Convenções de Código](#convenções-de-código)
- [Desenvolvendo Módulos](#desenvolvendo-módulos)
- [Testes](#testes)
- [Debugging](#debugging)
- [Build e Deploy](#build-e-deploy)
- [API Interna](#api-interna)
- [Boas Práticas](#boas-práticas)

## 🛠️ Configuração do Ambiente

### Pré-requisitos
```bash
# Verifique se tem as versões corretas
node --version  # >= 18.0.0
npm --version   # >= 8.0.0
git --version   # >= 2.25.0
```

### Passo a Passo

#### 1. Clone o Repositório
```bash
git clone https://github.com/seu-usuario/writebee.git
cd writebee
```

#### 2. Instale Dependências
```bash
npm install
```

#### 3. Configure Chrome
1. Abra `chrome://extensions/`
2. Ative "Modo do desenvolvedor"
3. Clique em "Carregar sem compactação"
4. Selecione a pasta do projeto

#### 4. Ambiente de Desenvolvimento
```bash
# Modo desenvolvimento (watch files)
npm run dev

# Verificar linting
npm run lint

# Executar testes
npm test
```

### Configuração do Editor

#### VS Code (Recomendado)
```json
// .vscode/settings.json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "files.associations": {
    "*.css": "css",
    "*.html": "html",
    "*.js": "javascript"
  }
}
```

#### Extensões Recomendadas
- ESLint
- Prettier
- Chrome Debugger
- GitLens

## 📁 Estrutura do Projeto

```
writebee/
├── manifest.json          # Configuração da extensão
├── background.js         # Service Worker
├── content.js           # Script principal
├── side_panel.html      # Interface do painel
├── side_panel.js        # Lógica do painel
├── styles.css           # Estilos globais
├── modules/             # Módulos de funcionalidade
│   ├── ai.js           # Núcleo de IA
│   ├── ragEngine.js    # Motor RAG
│   ├── gmail.js        # Integração Gmail
│   ├── youtube.js      # Integração YouTube
│   └── ... (30+ outros)
├── libs/               # Bibliotecas externas
│   └── pdf.min.js     # PDF.js
├── icons/              # Ícones da extensão
├── imagenes/           # Imagens e screenshots
├── docs/              # Documentação
├── tests/             # Testes
├── package.json       # Dependências Node.js
└── README.md          # Documentação principal
```

### Arquivos Principais

#### manifest.json
```json
{
  "manifest_version": 3,
  "name": "WriteBee",
  "version": "1.2.0",
  "permissions": ["activeTab", "scripting", "storage"],
  "content_scripts": [{
    "matches": ["<all_urls>"],
    "js": ["content.js"],
    "css": ["styles.css"]
  }]
}
```

#### content.js
```javascript
// Ponto de entrada principal
import ModuleLoader from './modules/loader.js';

class WriteBeeContent {
  constructor() {
    this.modules = new ModuleLoader();
    this.init();
  }
  
  async init() {
    await this.modules.loadForCurrentUrl();
    this.setupEventListeners();
  }
}
```

## 📝 Convenções de Código

### JavaScript/ES6+

#### Imports/Exports
```javascript
// Named exports para utilitários
export function helperFunction() { /* ... */ }
export const CONSTANT_VALUE = 42;

// Default export para classes/módulos principais
export default class MainClass { /* ... */ }

// Import correto
import MainClass, { helperFunction, CONSTANT_VALUE } from './module.js';
```

#### Nomenclatura
```javascript
// Classes - PascalCase
class UserSettings { /* ... */ }

// Funções/Variáveis - camelCase
function calculateScore() { /* ... */ }
const userPreferences = { /* ... */ };

// Constantes - UPPER_SNAKE_CASE
const MAX_RETRY_ATTEMPTS = 3;
const API_ENDPOINTS = { /* ... */ };

// Arquivos - kebab-case
// user-settings.js, ai-processor.js
```

#### Documentação
```javascript
/**
 * Processa texto usando IA local
 * @param {string} text - Texto para processar
 * @param {Object} options - Opções de processamento
 * @param {string} options.action - Ação (summarize, translate, etc.)
 * @param {string} [options.language='pt'] - Idioma para tradução
 * @returns {Promise<string>} Texto processado
 * @throws {Error} Se o texto estiver vazio
 * @example
 * const result = await processText('Texto longo', { action: 'summarize' });
 */
async function processText(text, options = {}) {
  if (!text?.trim()) {
    throw new Error('Texto não pode estar vazio');
  }
  // Implementação...
}
```

### HTML/CSS

#### HTML Semântico
```html
<!-- Use elementos semânticos -->
<section class="chat-container">
  <header class="chat-header">
    <h2>Conversa com IA</h2>
  </header>
  <main class="chat-messages">
    <!-- Mensagens aqui -->
  </main>
  <footer class="chat-input">
    <!-- Input aqui -->
  </footer>
</section>
```

#### CSS BEM
```css
/* Block */
.chat-container { /* ... */ }

/* Element */
.chat-container__header { /* ... */ }
.chat-container__messages { /* ... */ }

/* Modifier */
.chat-container--dark { /* ... */ }
.chat-container__message--user { /* ... */ }
```

#### Variáveis CSS
```css
:root {
  /* Cores principais */
  --writebee-primary: #4f46e5;
  --writebee-secondary: #7c3aed;
  
  /* Espaçamento */
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  
  /* Tipografia */
  --font-family: 'Inter', sans-serif;
  --font-size-base: 14px;
}

.chat-container {
  background: var(--writebee-primary);
  padding: var(--spacing-md);
  font-family: var(--font-family);
}
```

## 🧩 Desenvolvendo Módulos

### Estrutura de Módulo

#### Template Básico
```javascript
// modules/meu-modulo.js
export default {
  // Nome único do módulo
  name: 'meu-modulo',
  
  // Configuração de carregamento
  config: {
    matches: ['*://*.exemplo.com/*'],  // URLs onde carrega
    runAt: 'document_idle',            // document_start, document_end, document_idle
    allFrames: false                   // Carregar em iframes?
  },
  
  // Dependências de outros módulos
  dependencies: ['ai', 'ui'],
  
  // Inicialização
  async init() {
    // Setup inicial
    this.setupEventListeners();
    this.injectUI();
  },
  
  // Métodos públicos
  actions: {
    processarTexto(texto) {
      return this.processar(texto);
    }
  },
  
  // Métodos privados
  setupEventListeners() {
    // Event listeners específicos
  },
  
  injectUI() {
    // Injetar elementos UI
  },
  
  // Cleanup (opcional)
  cleanup() {
    // Remover event listeners, elementos DOM, etc.
  }
};
```

#### Módulo de Integração (Exemplo: Twitter)
```javascript
// modules/twitter.js
export default {
  name: 'twitter',
  
  config: {
    matches: ['*://twitter.com/*', '*://x.com/*'],
    runAt: 'document_idle'
  },
  
  async init() {
    // Aguardar elemento específico do Twitter
    await this.waitForElement('.public-DraftEditor-content');
    this.setupTweetComposer();
  },
  
  async waitForElement(selector, timeout = 10000) {
    return new Promise((resolve, reject) => {
      const interval = setInterval(() => {
        const element = document.querySelector(selector);
        if (element) {
          clearInterval(interval);
          resolve(element);
        }
      }, 100);
      
      setTimeout(() => {
        clearInterval(interval);
        reject(new Error(`Elemento ${selector} não encontrado`));
      }, timeout);
    });
  },
  
  setupTweetComposer() {
    const editor = document.querySelector('.public-DraftEditor-content');
    if (!editor) return;
    
    // Adicionar botão do WriteBee
    const button = this.createWriteBeeButton();
    editor.parentElement.appendChild(button);
  },
  
  createWriteBeeButton() {
    const button = document.createElement('button');
    button.className = 'writebee-tweet-button';
    button.innerHTML = '🐝 WriteBee';
    button.onclick = () => this.openTweetAssistant();
    return button;
  },
  
  async openTweetAssistant() {
    // Lógica do assistente de tweets
    const tweetText = this.getCurrentTweetText();
    const suggestions = await this.generateTweetSuggestions(tweetText);
    this.showSuggestions(suggestions);
  }
};
```

### Sistema de Módulos

#### ModuleLoader
```javascript
// modules/loader.js
export default class ModuleLoader {
  constructor() {
    this.modules = new Map();
    this.loadedModules = new Set();
  }
  
  async loadForUrl(url) {
    const moduleNames = this.getModulesForUrl(url);
    
    for (const moduleName of moduleNames) {
      if (!this.loadedModules.has(moduleName)) {
        await this.loadModule(moduleName);
      }
    }
  }
  
  async loadModule(moduleName) {
    try {
      const module = await import(`./${moduleName}.js`);
      const instance = module.default;
      
      // Verificar dependências
      await this.checkDependencies(instance);
      
      // Inicializar
      await instance.init();
      
      this.modules.set(moduleName, instance);
      this.loadedModules.add(moduleName);
      
    } catch (error) {
      console.error(`Erro ao carregar módulo ${moduleName}:`, error);
    }
  }
  
  async checkDependencies(module) {
    const deps = module.dependencies || [];
    for (const dep of deps) {
      if (!this.loadedModules.has(dep)) {
        await this.loadModule(dep);
      }
    }
  }
}
```

### Comunicação entre Módulos

#### Event Bus
```javascript
// modules/event-bus.js
export default class EventBus {
  constructor() {
    this.events = new Map();
  }
  
  on(event, callback) {
    if (!this.events.has(event)) {
      this.events.set(event, new Set());
    }
    this.events.get(event).add(callback);
  }
  
  off(event, callback) {
    if (this.events.has(event)) {
      this.events.get(event).delete(callback);
    }
  }
  
  emit(event, data) {
    if (this.events.has(event)) {
      this.events.get(event).forEach(callback => {
        try {
          callback(data);
        } catch (error) {
          console.error(`Erro no callback do evento ${event}:`, error);
        }
      });
    }
  }
}

// Uso em módulos
import EventBus from './event-bus.js';
const events = new EventBus();

// Em um módulo
events.on('text-selected', (text) => {
  // Processar texto selecionado
});

// Em outro módulo
events.emit('text-selected', selectedText);
```

## 🧪 Testes

### Configuração de Testes

#### package.json
```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:e2e": "jest tests/e2e/"
  },
  "jest": {
    "testEnvironment": "jsdom",
    "setupFiles": ["./tests/setup.js"],
    "moduleNameMapper": {
      "^@modules/(.*)$": "<rootDir>/modules/$1"
    }
  }
}
```

#### Setup de Testes
```javascript
// tests/setup.js
// Mock do Chrome API
global.chrome = {
  runtime: {
    sendMessage: jest.fn(),
    onMessage: {
      addListener: jest.fn()
    }
  },
  storage: {
    local: {
      get: jest.fn(),
      set: jest.fn()
    }
  },
  ai: {
    create: jest.fn()
  }
};

// Mock do DOM
global.document.body.innerHTML = `
  <div id="test-container"></div>
`;
```

### Exemplos de Testes

#### Teste Unitário
```javascript
// tests/unit/ai.test.js
import AIModule from '@modules/ai';

describe('AIModule', () => {
  let aiModule;
  
  beforeEach(() => {
    aiModule = new AIModule();
    chrome.ai.create.mockClear();
  });
  
  test('summarize calls Chrome AI API', async () => {
    const mockSession = {
      prompt: jest.fn().mockResolvedValue('Resumo gerado')
    };
    chrome.ai.create.mockResolvedValue(mockSession);
    
    const result = await aiModule.summarize('Texto longo para resumir');
    
    expect(chrome.ai.create).toHaveBeenCalledWith('languageModel', expect.any(Object));
    expect(mockSession.prompt).toHaveBeenCalled();
    expect(result).toBe('Resumo gerado');
  });
  
  test('throws error for empty text', async () => {
    await expect(aiModule.summarize('')).rejects.toThrow('Texto não pode estar vazio');
  });
});
```

#### Teste de Integração
```javascript
// tests/integration/gmail.test.js
describe('Gmail Integration', () => {
  beforeAll(async () => {
    // Setup do DOM do Gmail
    document.body.innerHTML = `
      <div class="Am Al editable">
        <div class="public-DraftEditor-content"></div>
      </div>
    `;
  });
  
  test('injects WriteBee button in Gmail composer', async () => {
    const gmailModule = await import('@modules/gmail');
    await gmailModule.default.init();
    
    const button = document.querySelector('.writebee-gmail-button');
    expect(button).not.toBeNull();
    expect(button.textContent).toContain('WriteBee');
  });
});
```

#### Teste E2E
```javascript
// tests/e2e/workflow.test.js
describe('Complete Workflow', () => {
  test('user can summarize text from selection', async () => {
    // 1. Simular seleção de texto
    document.body.innerHTML = `
      <p id="content">Texto muito longo que precisa ser resumido...</p>
    `;
    
    const range = document.createRange();
    range.selectNode(document.getElementById('content'));
    window.getSelection().addRange(range);
    
    // 2. Simular clique no menu de contexto
    const event = new MouseEvent('contextmenu', { bubbles: true });
    document.getElementById('content').dispatchEvent(event);
    
    // 3. Verificar se menu aparece
    const menu = document.querySelector('.writebee-context-menu');
    expect(menu).not.toBeNull();
    
    // 4. Simular clique em "Resumir"
    const summarizeButton = menu.querySelector('[data-action="summarize"]');
    summarizeButton.click();
    
    // 5. Verificar se resultado aparece
    await new Promise(resolve => setTimeout(resolve, 100));
    const result = document.querySelector('.writebee-result');
    expect(result).not.toBeNull();
    expect(result.textContent.length).toBeLessThan(100); // Resumo deve ser menor
  });
});
```

## 🔍 Debugging

### Ferramentas do Chrome

#### DevTools para Extensões
1. **Background Script**: `chrome://extensions/` → WriteBee → "Service Worker"
2. **Content Scripts**: DevTools da página → Sources → Content Scripts
3. **Popup/Panel**: Clique direito no ícone → "Inspect"

#### Console Logging
```javascript
// Debug helper
const debug = {
  log: (message, data) => {
    if (process.env.NODE_ENV === 'development') {
      console.log(`[WriteBee] ${message}`, data);
    }
  },
  
  error: (message, error) => {
    console.error(`[WriteBee ERROR] ${message}`, error);
  },
  
  time: (label) => {
    if (process.env.NODE_ENV === 'development') {
      console.time(`[WriteBee] ${label}`);
    }
  },
  
  timeEnd: (label) => {
    if (process.env.NODE_ENV === 'development') {
      console.timeEnd(`[WriteBee] ${label}`);
    }
  }
};

// Uso
debug.time('process-text');
const result = await processText(text);
debug.timeEnd('process-text');
debug.log('Text processed', { length: result.length });
```

#### Breakpoints Condicionais
```javascript
// No código
if (window.DEBUG && text.length > 1000) {
  debugger; // Pausa apenas em desenvolvimento com texto longo
}

// No DevTools
// Use conditional breakpoints com expressões como:
// text.includes('importante') || url.includes('gmail.com')
```

### Common Debugging Scenarios

#### Módulo Não Carrega
1. Verifique `matches` no config do módulo
2. Confira console por erros de import
3. Teste em modo anônimo (sem cache)

#### Comunicação Falha
1. Verifique se mensagens estão sendo enviadas
2. Confira listeners no background script
3. Use `chrome.runtime.lastError`

#### Performance Issues
1. Use Performance tab no DevTools
2. Verifique memory leaks com Memory tab
3. Use `debug.time()` para medir operações

## 📦 Build e Deploy

### Processo de Build

#### Webpack Configuration
```javascript
// webpack.config.js
const path = require('path');

module.exports = {
  entry: {
    content: './content.js',
    background: './background.js',
    side_panel: './side_panel.js'
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].js'
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['@babel/preset-env']
          }
        }
      }
    ]
  },
  optimization: {
    minimize: true,
    splitChunks: {
      chunks: 'all'
    }
  }
};
```

#### Scripts de Build
```json
{
  "scripts": {
    "build": "webpack --mode production",
    "build:dev": "webpack --mode development",
    "analyze": "webpack --mode production --profile --json > stats.json",
    "package": "npm run build && zip -r writebee.zip dist/ icons/ manifest.json"
  }
}
```

### Deploy para Chrome Web Store

#### Preparação
1. **Version bump**: Atualize `manifest.json`
2. **Changelog**: Atualize `CHANGELOG.md`
3. **Screenshots**: Atualize imagens de demonstração
4. **Description**: Atualize descrição da loja

#### Package
```bash
npm run package
# Cria writebee.zip pronto para upload
```

#### Upload
1. Acesse [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole)
2. Upload novo pacote
3. Preencha metadados
4. Submeta para revisão

### Continuous Integration

#### GitHub Actions
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '18'
      - run: npm ci
      - run: npm test
      - run: npm run lint
  
  build:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v2
        with:
          name: writebee-package
          path: writebee.zip
```

## 🔌 API Interna

### WriteBee Core API

#### AI Module
```javascript
import ai from '@modules/ai';

// Text processing
const summary = await ai.summarize(text, { length: 'medium' });
const translation = await ai.translate(text, { to: 'es' });
const rewrite = await ai.rewrite(text, { style: 'professional' });

// Chat
const response = await ai.chat(message, { context: pageContent });

// Grammar check
const corrections = await ai.checkGrammar(text);
```

#### RAG Engine
```javascript
import rag from '@modules/ragEngine';

// Index content
await rag.index(pageContent);

// Query with context
const answer = await rag.query('What is the main topic?', {
  k: 3, // Number of chunks to retrieve
  threshold: 0.7 // Similarity threshold
});

// Clear index
rag.clear();
```

#### Storage
```javascript
import storage from '@modules/storage';

// Save data
await storage.set('chatHistory', messages);

// Load data
const history = await storage.get('chatHistory');

// Remove data
await storage.remove('chatHistory');
```

### Event System
```javascript
import events from '@modules/event-bus';

// Listen to events
events.on('text-selected', (text) => {
  // Show floating toolbar
});

events.on('ai-response', (response) => {
  // Display result
});

// Emit events
events.emit('action-triggered', {
  action: 'summarize',
  text: selectedText
});
```

## ✅ Boas Práticas

### Performance
1. **Lazy loading**: Carregue módulos apenas quando necessário
2. **Debounce events**: Eventos de scroll/resize
3. **Memory management**: Limpe event listeners e referências DOM
4. **Chunk processing**: Textos longos em partes

### Segurança
1. **Sanitize input**: Sempre valide entrada do usuário
2. **Content Security Policy**: Restrinja fontes de script
3. **Permission minimalism**: Peça apenas permissões necessárias
4. **No eval**: Nunca use eval() ou Function constructor

### Manutenibilidade
1. **Single responsibility**: Módulos com uma responsabilidade clara
2. **Documentação**: Comente código complexo
3. **Consistência**: Siga convenções estabelecidas
4. **Testing**: Mantenha boa cobertura de testes

### UX
1. **Feedback visual**: Mostre progresso para operações longas
2. **Error handling**: Trate erros graciosamente
3. **Accessibility**: Suporte a teclado e leitores de tela
4. **Responsive design**: Funcione em diferentes tamanhos de tela

---

<div align="center">

**💻 Happy coding! O WriteBee é feito pela comunidade, para a comunidade.**

[Voltar para Documentação →](../docs/README.md)

</div>