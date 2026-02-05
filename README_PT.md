# WriteBee - Assistente de IA Local para Chrome 🐝

<div align="center">

[![Versão Chrome](https://img.shields.io/badge/Chrome-138%2B-amarelo?logo=googlechrome)](https://www.google.com/chrome/)
[![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-azul.svg)](LICENSE)
[![Versão](https://img.shields.io/badge/Vers%C3%A3o-1.2-verde.svg)](manifest.json)

**Transforme sua experiência de navegação com poderosas capacidades de IA local**

[Funcionalidades](#-funcionalidades) • [Instalação](#-instalação) • [Como Usar](#-como-usar) • [Tecnologia](#-tecnologia) • [Contribuindo](#-contribuindo)

</div>

---

## 📋 Visão Geral

WriteBee é uma extensão avançada para Chrome que traz capacidades de IA de ponta diretamente para seu navegador usando as APIs de IA integradas do Chrome. Processe texto, analise imagens, transcreva áudio, converse com páginas web e PDFs - tudo rodando localmente em seu dispositivo com privacidade total.

<div align="center">
  <img src="imagenes/toolbar.png" alt="Barra de Ferramentas Flutuante"/>
  <br/><em>Barra de Ferramentas Flutuante do WriteBee com Ações de IA</em>
</div>

---

## ✨ Funcionalidades

### 🤖 Processamento de Texto com IA

Transforme qualquer texto na web com ações inteligentes de IA:

- **Resumir** - Gere resumos concisos de conteúdo extenso usando divisão hierárquica
- **Traduzir** - Tradução multi-idioma com detecção automática de linguagem
- **Reescrever** - Melhore a clareza e profissionalismo do seu texto
- **Explicar** - Obtenha explicações claras de conceitos complexos
- **Verificar Gramática** - Correção avançada de gramática e ortografia usando a API Proofreader do Chrome
  - Detecção de erros em tempo real com sublinhados coloridos
  - Sugestões de correção com explicações
  - Botão "Corrigir Tudo" para aplicar correções instantaneamente
  - Estatísticas detalhadas de erros e correções agrupadas
- **Expandir Texto** - Adicione detalhes, exemplos e profundidade à sua escrita
- **Gerar Texto** - Criação de conteúdo com IA em campos editáveis

### 🎙️ Processamento de Áudio e Voz

<div align="center">
  <img src="imagenes/audio_record.png" alt="Gravação de Áudio"/>
  <br/><em>Interface de Gravação de Voz e Transcrição</em>
</div>

- **Entrada de Voz** - Grave áudio diretamente no navegador
- **Transcrição** - Converta fala em texto com alta precisão
- **Resumo de Áudio** - Obtenha resumos de conteúdo falado
- **Suporte Multi-formato** - Funciona com vários formatos de áudio (WebM, MP3)

### 🖼️ Análise de Imagens e OCR

<div align="center">
  <img src="imagenes/image_processing.png" alt="Processamento de Imagens"/>
  <br/><em>Análise de Imagens com IA e Extração de Texto</em>
</div>

WriteBee pode analisar e extrair informações de imagens:

- **Descrição de Imagens** - Obtenha descrições detalhadas de imagens
- **OCR (Extrair Texto)** - Extraia texto de imagens e capturas de tela
- **Explicar Imagens** - Compreenda diagramas complexos e conteúdo visual
- **Ações Contextuais** - Botões de ação flutuantes em imagens médias/grandes

<div align="center">
  <img src="imagenes/image_description.png" alt="Exemplo de Descrição de Imagem"/>
  <br/><em>Descrição Detalhada de Imagem e Resultados de OCR</em>
</div>

### 🎯 Integrações Específicas por Plataforma

WriteBee integra-se perfeitamente com plataformas populares para melhorar seu fluxo de trabalho:

#### 📺 YouTube

<div align="center">
  <img src="imagenes/youtube.png" alt="Integração YouTube"/>
  <br/><em>Painel de Resumo Automático de Vídeos</em>
</div>

- **Resumo Automático de Vídeos** - Obtenha resumos instantâneos de qualquer vídeo com legendas
- **Divisão Hierárquica** - Processe vídeos de qualquer duração eficientemente
- **Acompanhamento de Progresso** - Feedback visual durante o resumo
- **Copiar & Regenerar** - Copie ou regenere resumos facilmente

#### 📧 Gmail & Outlook

<table>
  <tr>
    <td align="center">
      <img src="imagenes/create mail on gmail.png" alt="Compositor de Email com IA no Gmail"/>
      <br/><em>Compositor de Email com IA no Gmail</em>
    </td>
    <td align="center">
      <img src="imagenes/create mail on oulook.png" alt="Compositor de Email com IA no Outlook"/>
      <br/><em>Compositor de Email com IA no Outlook</em>
    </td>
    <td align="center">
      <img src="imagenes/email templates.png" alt="Modelos de Email"/>
      <br/><em>15+ Modelos Profissionais</em>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="imagenes/gmail_response.png" alt="Email Gerado"/>
      <br/><em>Conteúdo de Email Gerado</em>
    </td>
    <td align="center">
      <img src="imagenes/gmail_new_message.png" alt="Integração Gmail"/>
      <br/><em>Integração com Composição do Gmail</em>
    </td>
    <td align="center">
      <img src="imagenes/gmail_summary.png" alt="Resumo de Email" style="max-width: 100%;"/>
      <br/><em>Resumo e Análise de Email</em>
    </td>
  </tr>
</table>

**Compositor de Email com IA e Modelos:**
- **15+ Modelos Profissionais** - Modelos pré-definidos para cenários comuns de email:
  - Email Profissional de Negócios
  - Email de Acompanhamento
  - Email de Agradecimento
  - Email de Apresentação
  - Apresentação de Membro da Equipe
  - Solicitação de Reunião
  - Email de Feedback
  - Email de Desculpas
  - Email de Anúncio
  - Email de Solicitação
  - Email de Proposta
  - Email de Lembrete
  - Email de Parabéns
  - Email de Boas-vindas
  - Email de Atualização de Status
- **Dicas Inteligentes de Modelos** - Conselhos contextuais para cada tipo de modelo
- **Opções Personalizáveis** - Controle Comprimento, Formalidade, Formato e Tom
- **Streaming em Tempo Real** - Assista seu email sendo gerado progressivamente
- **Suporte Multi-idioma** - Gere emails em Inglês, Espanhol, Francês, Alemão, Português e Italiano
- **Ações Rápidas** - Insira no Gmail, Copie ou Regere com um clique
- **Resumo de Emails** - Obtenha os pontos principais de longas conversas de email
- **Sugestões de Resposta Inteligente** - Gere respostas apropriadas instantaneamente

#### 💼 LinkedIn & Twitter

<div align="center">
  <img src="imagenes/linkedin.png" alt="Integração LinkedIn"/>
  <br/><em>Assistente de Postagem no LinkedIn</em>
</div>

- **Gerador de Postagens** - Crie conteúdo profissional para LinkedIn e Twitter
- **Otimização de Hashtags** - Sugestões inteligentes de hashtags relevantes
- **Análise de Tom** - Ajuste o tom para diferentes audiências
- **Modelos de Conteúdo** - Modelos para anúncios, atualizações e networking

#### 💻 GitHub

<div align="center">
  <img src="imagenes/github.png" alt="Integração GitHub"/>
  <br/><em>Assistente de Código no GitHub</em>
</div>

- **Explicação de Código** - Compreenda código complexo com explicações claras
- **Geração de README** - Crie documentação profissional para repositórios
- **Análise de Issues** - Resuma e categorize issues do GitHub
- **Comentários de Pull Request** - Gere feedback construtivo para PRs

### 💬 Chat Contextual com Páginas Web (RAG)

<div align="center">
  <img src="imagenes/chat_with_page.png" alt="Chat com Página Web"/>
  <br/><em>Chat Inteligente com Conteúdo da Página Atual</em>
</div>

Converse com qualquer página web ou documento PDF como se estivesse falando com um especialista:

- **Motor RAG Local** - Sistema de Recuperação Aumentada por Geração rodando 100% no dispositivo
- **Indexação em Tempo Real** - Analisa e indexa o conteúdo da página automaticamente
- **Perguntas Contextuais** - Faça perguntas específicas sobre o conteúdo
- **Resumos Inteligentes** - Obtenha resumos personalizados baseados em seus interesses
- **Suporte a PDFs** - Carregue e converse com documentos PDF locais
- **Histórico de Conversa** - Mantenha o contexto entre mensagens

### 📚 Biblioteca de Prompts

<div align="center">
  <img src="imagenes/prompt_library.png" alt="Biblioteca de Prompts"/>
  <br/><em>Organize e Reutilize seus Prompts Favoritos</em>
</div>

- **Coleção Personalizável** - Salve e organize seus prompts mais úteis
- **Categorias Inteligentes** - Organize por tipo de tarefa (escrita, análise, código, etc.)
- **Busca Rápida** - Encontre prompts rapidamente com busca por palavras-chave
- **Compartilhamento Fácil** - Copie prompts com um clique para reutilização

### 🔧 Painel Lateral de Chat

<div align="center">
  <img src="imagenes/side_panel.png" alt="Painel Lateral de Chat"/>
  <br/><em>Interface Principal de Chat do WriteBee</em>
</div>

Acesse todas as funcionalidades do WriteBee através do painel lateral:

- **Chat Geral** - Converse com a IA para brainstorming e assistência geral
- **Histórico Completo** - Acesse todas as conversas anteriores
- **Configurações Rápidas** - Ajuste preferências de um clique
- **Acesso a Todas as Funcionalidades** - Menu unificado para todas as ferramentas

---

## 🚀 Instalação

### Pré-requisitos

- **Google Chrome** versão 138 ou superior
- **Sistema Operacional**: Windows 10/11, macOS 10.15+, Linux
- **Memória RAM**: 8GB mínimo recomendado (para processamento de IA local)

### Método 1: Instalação a partir do Código Fonte

1. **Clone ou baixe o repositório**
   ```bash
   git clone https://github.com/seu-usuario/writebee.git
   ```

2. **Abra o Chrome e vá para `chrome://extensions/`**

3. **Ative o "Modo do desenvolvedor"** (canto superior direito)

4. **Clique em "Carregar sem compactação"**

5. **Selecione a pasta do projeto WriteBee**

6. **A extensão será instalada e aparecerá na barra de extensões**

### Método 2: Instalação a partir do Chrome Web Store
*(Disponível em breve)*

### Verificação da Instalação

1. Após instalar, você verá o ícone da abelha 🐝 na barra de extensões
2. Clique no ícone para abrir o painel lateral
3. Selecione algum texto em qualquer página web e clique com o botão direito para ver as opções do WriteBee

---

## 📖 Como Usar

### Uso Básico

1. **Seleção de Texto**: Selecione qualquer texto em uma página web
2. **Menu de Contexto**: Clique com o botão direito e escolha uma ação do WriteBee
3. **Barra de Ferramentas Flutuante**: Aparece automaticamente ao selecionar texto
4. **Painel Lateral**: Clique no ícone da extensão para acessar todas as funcionalidades

### Funcionalidades Principais

#### 📝 Processamento de Texto
1. Selecione o texto que deseja processar
2. Clique com o botão direito ou use a barra flutuante
3. Escolha a ação desejada (Resumir, Traduzir, Reescrever, etc.)
4. Aguarde o processamento (normalmente 2-5 segundos)
5. Revise e use o resultado

#### 🖼️ Análise de Imagens
1. Clique com o botão direito em qualquer imagem
2. Escolha "WriteBee: Descrever Imagem" ou "WriteBee: Extrair Texto (OCR)"
3. Para imagens grandes, botões flutuantes aparecerão automaticamente
4. Aguarde a análise (depende do tamanho da imagem)

#### 🎙️ Transcrição de Áudio
1. No painel lateral, clique no ícone de microfone
2. Conceda permissão para usar o microfone
3. Grave sua mensagem (até 60 segundos)
4. Clique em parar - a transcrição aparecerá automaticamente

#### 💬 Chat com Páginas Web
1. Navegue até a página que deseja analisar
2. Abra o painel lateral do WriteBee
3. O sistema automaticamente indexará o conteúdo da página
4. Faça perguntas sobre o conteúdo
5. Para PDFs, arraste e solte o arquivo no painel lateral

### Dicas e Truques

- **Atalhos de Teclado**: Use `Ctrl+Shift+B` (Windows/Linux) ou `Cmd+Shift+B` (Mac) para abrir rapidamente o painel lateral
- **Seleção Múltipla**: Para textos muito longos, o WriteBee usa divisão inteligente automaticamente
- **Personalização**: Ajuste o comportamento nas configurações do painel lateral
- **Histórico**: Todas as interações são salvas localmente para referência futura

---

## 🔧 Tecnologia

### Stack Tecnológica

- **Plataforma**: Chrome Extension (Manifest V3)
- **IA Local**: Chrome AI API (`chrome.ai`)
- **Processamento de Texto**: Language Model API
- **OCR e Análise de Imagens**: Multimodal API
- **Armazenamento**: `chrome.storage.local`
- **Interface**: HTML5, CSS3, JavaScript Vanilla
- **PDF Processing**: PDF.js
- **Áudio**: Web Audio API, MediaRecorder API

### Arquitetura

```
WriteBee/
├── manifest.json          # Configuração da extensão
├── background.js         # Service Worker (background)
├── content.js           # Script principal de conteúdo
├── side_panel.html      # Interface do painel lateral
├── side_panel.js        # Lógica do painel lateral
├── modules/             # Módulos de funcionalidades
│   ├── ai.js           # Núcleo de IA
│   ├── ragEngine.js    # Motor RAG local
│   ├── multimodal.js   # Processamento multimodal
│   ├── gmail.js        # Integração Gmail
│   └── ... (30+ módulos)
├── libs/               # Bibliotecas externas
│   └── pdf.min.js     # PDF.js
└── icons/              # Ícones da extensão
```

### Privacidade e Segurança

✅ **100% Local**: Todo processamento de IA ocorre no seu dispositivo  
✅ **Sem Dados na Nuvem**: Nenhum dado é enviado para servidores externos  
✅ **Sem Rastreamento**: Não coletamos dados de uso ou analytics  
✅ **Open Source**: Código totalmente aberto para auditoria  

---

## 🤝 Contribuindo

Adoraríamos sua contribuição para tornar o WriteBee ainda melhor!

### Como Contribuir

1. **Reportar Bugs**
   - Use a [página de Issues](https://github.com/seu-usuario/writebee/issues)
   - Inclua detalhes do Chrome, sistema operacional e passos para reproduzir

2. **Sugerir Funcionalidades**
   - Abra uma issue com a tag "feature request"
   - Descreva o caso de uso e benefícios esperados

3. **Contribuir com Código**
   - Fork o repositório
   - Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
   - Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
   - Push para a branch (`git push origin feature/AmazingFeature`)
   - Abra um Pull Request

### Diretrizes de Desenvolvimento

- **Teste Localmente**: Sempre teste as mudanças antes de submeter
- **Documentação**: Atualize a documentação relevante
- **Código Limpo**: Siga os padrões existentes no código
- **Comentários**: Adicione comentários para código complexo

### Ambiente de Desenvolvimento

1. Clone o repositório
2. Carregue a extensão no Chrome em modo desenvolvedor
3. Use `chrome://extensions/` para recarregar após mudanças
4. Use as ferramentas de desenvolvedor do Chrome para debugging

---

## ❓ FAQ

### Perguntas Frequentes

**Q: O WriteBee funciona offline?**  
A: Sim! Como todo o processamento é local, o WriteBee funciona completamente offline após a instalação.

**Q: Quais idiomas são suportados?**  
A: O WriteBee suporta múltiplos idiomas para tradução e geração de texto: Inglês, Espanhol, Francês, Alemão, Português, Italiano e mais.

**Q: É necessário pagar para usar?**  
A: Não, o WriteBee é completamente gratuito e open-source.

**Q: Meus dados são seguros?**  
A: Absolutamente. Todo processamento ocorre localmente no seu dispositivo. Nenhum dado é enviado para servidores externos.

**Q: Funciona em outros navegadores?**  
A: Atualmente apenas no Chrome, pois utiliza APIs específicas do Chrome. Suporte para outros navegadores baseados em Chromium está planejado.

**Q: Posso usar com arquivos PDF grandes?**  
A: Sim, o WriteBee usa processamento incremental para lidar com PDFs grandes eficientemente.

**Q: Como desinstalar?**  
A: Vá para `chrome://extensions/`, encontre o WriteBee e clique em "Remover".

---

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

---

## 🙏 Agradecimentos

- Equipe do Chrome por desenvolver as APIs de IA locais
- Comunidade open-source por todas as bibliotecas incríveis
- Todos os contribuidores e testadores do WriteBee

---

<div align="center">

**🐝 Transforme sua navegação com IA local e privacidade total**

[Reportar Bug](https://github.com/seu-usuario/writebee/issues) • [Sugerir Funcionalidade](https://github.com/seu-usuario/writebee/issues) • [Contribuir](https://github.com/seu-usuario/writebee/pulls)

</div>