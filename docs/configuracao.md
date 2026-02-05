# ⚙️ Configuração e Personalização do WriteBee

Aprenda a configurar e personalizar o WriteBee para maximizar sua produtividade e adaptá-lo ao seu fluxo de trabalho específico.

## 🎛️ Painel de Configurações

### Acessando as Configurações
1. **Abra o painel lateral** do WriteBee (Ctrl+Shift+B)
2. **Clique no ícone de engrenagem** ⚙️ no canto superior direito
3. **Navegue pelas abas** de configurações disponíveis

### Visão Geral das Abas
```
Configurações do WriteBee
├── Geral
├── Texto e Idioma
├── Integrações
├── Privacidade
├── Atalhos
├── Aparência
└── Avançado
```

## 🔧 Configurações Gerais

### Comportamento Padrão
```javascript
{
  // Comportamento ao iniciar
  "abrirPainelAutomaticamente": false,
  "manterSessaoAtiva": true,
  
  // Notificações
  "notificacoesConclusao": true,
  "somConclusao": false,
  
  // Desempenho
  "cacheAtivado": true,
  "limparCacheAutomaticamente": "7dias",
  
  // Atualizações
  "verificarAtualizacoes": true,
  "atualizacoesAutomaticas": false
}
```

### Recomendações por Perfil
| Perfil | Configurações Recomendadas |
|--------|----------------------------|
| **Usuário Casual** | Notificações ativas, Cache 7 dias |
| **Profissional** | Sessão ativa, Cache 30 dias |
| **Desenvolvedor** | Atualizações automáticas, Debug ativo |
| **Acadêmico** | Citações ativas, Formalidade alta |

## 🌐 Texto e Idioma

### Configurações de Idioma
```javascript
{
  // Idioma principal
  "idiomaInterface": "portugues",
  "idiomaRespostas": "portugues",
  
  // Tradução automática
  "traducaoAutomatica": false,
  "idiomasSuportados": ["pt", "en", "es", "fr", "de"],
  
  // Detecção de idioma
  "detectarIdiomaAutomaticamente": true,
  "idiomaFallback": "ingles"
}
```

### Formatação de Texto
```javascript
{
  // Comprimento de respostas
  "comprimentoPadrao": "medio",  // curto, medio, longo
  "comprimentoMaximo": 1000,
  
  // Formalidade
  "formalidadePadrao": "profissional",  // casual, profissional, academico
  "ajustarFormalidadeContexto": true,
  
  // Tom e estilo
  "tonalidadePadrao": "neutro",
  "incluirExemplos": true,
  "usarMarcadores": true
}
```

### Configurações por Tipo de Conteúdo
| Tipo de Conteúdo | Comprimento | Formalidade | Tom |
|------------------|-------------|-------------|-----|
| **Email profissional** | Médio | Profissional | Neutro |
| **Relatório técnico** | Longo | Acadêmico | Formal |
| **Post social** | Curto | Casual | Engajado |
| **Documentação** | Médio | Profissional | Claro |

## 🔗 Configurações de Integrações

### Gmail/Outlook
```javascript
{
  "gmail": {
    "ativado": true,
    "compositorAutomatico": true,
    "sugerirRespostas": true,
    "resumirThreads": true,
    "templatesFavoritos": ["profissional", "agradecimento", "followup"]
  },
  
  "outlook": {
    "ativado": true,
    "comportamentoSimilarGmail": true
  }
}
```

### YouTube
```javascript
{
  "youtube": {
    "ativado": true,
    "resumoAutomatico": true,
    "minimoLegendas": "pt,en",
    "comprimentoResumo": "medio",
    "extrairPontosChave": true
  }
}
```

### LinkedIn/Twitter
```javascript
{
  "linkedin": {
    "ativado": true,
    "sugerirHashtags": true,
    "otimizarComprimento": true,
    "tonPadrao": "profissional"
  },
  
  "twitter": {
    "ativado": true,
    "limiteCaracteres": 280,
    "sugerirHashtags": true
  }
}
```

### GitHub
```javascript
{
  "github": {
    "ativado": true,
    "explicarCodigo": true,
    "sugerirREADME": true,
    "analisarIssues": true
  }
}
```

## 🔒 Configurações de Privacidade

### Controle de Dados
```javascript
{
  // Processamento local
  "processamentoLocal": true,  // SEMPRE true no WriteBee
  "permitirCache": true,
  
  // Histórico
  "manterHistorico": true,
  "tempoRetencaoHistorico": "30dias",
  "excluirHistoricoAutomaticamente": true,
  
  // Dados temporários
  "limparDadosTemporarios": "aoFechar",
  "criptografarCache": false  // Opcional para maior segurança
}
```

### Permissões
```javascript
{
  // Microfone (para áudio)
  "permissaoMicrofone": "solicitar",
  "manterPermissao": true,
  
  // Acesso a páginas
  "acessoTodasPaginas": true,
  "excecoes": ["bancos", "sitesSensiveis"],
  
  // Armazenamento
  "limiteArmazenamento": "500MB",
  "alertarLimite": true
}
```

## ⌨️ Configurações de Atalhos

### Atalhos de Teclado Padrão
```javascript
{
  // Globais (funcionam em qualquer página)
  "abrirPainel": "Ctrl+Shift+B",
  "alternarBarraFerramentas": "Ctrl+Shift+W",
  
  // No painel
  "novoChat": "Ctrl+N",
  "limparChat": "Ctrl+L",
  "focarEntrada": "Ctrl+I",
  
  // Em seleção de texto
  "resumirSelecao": "Alt+R",
  "traduzirSelecao": "Alt+T",
  "reescreverSelecao": "Alt+E"
}
```

### Personalização de Atalhos
1. **Acesse Configurações → Atalhos**
2. **Clique no atalho que deseja modificar**
3. **Pressione a nova combinação de teclas**
4. **Clique em Salvar**

### Atalhos Recomendados por Perfil
| Perfil | Atalhos Essenciais |
|--------|-------------------|
| **Redator** | Resumir, Reescrever, Verificar Gramática |
| **Tradutor** | Traduzir, Alternar Idiomas |
| **Pesquisador** | Chat com Página, Extrair Pontos |
| **Gerente** | Resumir Email, Gerar Resposta |

## 🎨 Configurações de Aparência

### Tema e Cores
```javascript
{
  // Tema
  "tema": "sistema",  // claro, escuro, sistema
  "accentColor": "#4F46E5",  // Cor primária
  
  // Painel lateral
  "larguraPainel": "400px",
  "posicaoPainel": "direita",
  "transparencia": 0.95,
  
  // Barra de ferramentas
  "tamanhoIcones": "medio",
  "opacidadeBarra": 0.9,
  "mostrarSempre": false
}
```

### Personalização Visual
1. **Cores personalizadas**:
   - Escolha sua cor primária
   - Ajuste contraste para acessibilidade
   - Defina cores para estados (hover, ativo)

2. **Layout**:
   - Ajuste tamanho de fontes
   - Configure espaçamento
   - Escolha densidade (compacto, confortável, espaçado)

3. **Animações**:
   - Ative/desative transições
   - Ajuste velocidade de animações
   - Configure efeitos visuais

### Configurações de Acessibilidade
```javascript
{
  "acessibilidade": {
    "altoContraste": false,
    "tamanhoFonte": "medio",
    "reduzirAnimacoes": false,
    "leitorTelaCompativel": true,
    "atalhosTeclado": true
  }
}
```

## ⚡ Configurações Avançadas

### Desempenho
```javascript
{
  "desempenho": {
    // Processamento
    "threadsIA": "auto",  // auto, 1, 2, 4
    "tamanhoLote": 512,
    "limiteMemoria": "2GB",
    
    // Cache
    "tamanhoCache": "100MB",
    "politicaCache": "lru",
    
    // Otimizações
    "preCarregarModelos": true,
    "otimizarParaHardware": true
  }
}
```

### Debug e Logs
```javascript
{
  "debug": {
    "nivelLog": "info",  // error, warn, info, debug
    "arquivoLogs": true,
    "consoleDevTools": false,
    
    // Métricas
    "coletarMetricas": false,  // LOCAL apenas
    "tempoResposta": true,
    "usoMemoria": true,
    
    // Diagnóstico
    "testeAutomatico": false,
    "reportarErros": false  // Anônimo, opcional
  }
}
```

### Configurações de Rede (Offline First)
```javascript
{
  "rede": {
    // WriteBee é 100% offline, mas...
    "verificarAtualizacoes": true,
    "intervaloVerificacao": "24h",
    
    // Fallback (se implementado no futuro)
    "modoOfflinePrimario": true,
    "tentarReconexao": false
  }
}
```

## 📁 Configurações por Contexto

### Configurações por Site
```javascript
{
  "configuracoesPorSite": {
    "mail.google.com": {
      "comportamento": "email",
      "ativarCompositor": true,
      "templates": ["profissional", "resposta"]
    },
    
    "youtube.com": {
      "comportamento": "video",
      "resumoAutomatico": true,
      "idiomaPreferido": "pt"
    },
    
    "linkedin.com": {
      "comportamento": "social",
      "sugerirConteudo": true,
      "ton": "profissional"
    },
    
    "github.com": {
      "comportamento": "codigo",
      "explicarAutomaticamente": false
    }
  }
}
```

### Configurações por Tipo de Página
| Tipo de Página | Configurações Automáticas |
|----------------|---------------------------|
| **Email (Gmail/Outlook)** | Compositor ativo, Templates email |
| **Vídeo (YouTube)** | Resumo automático, Extrair pontos |
| **Rede Social** | Sugerir conteúdo, Otimizar length |
| **Documentação** | Explicar código, Sugerir melhorias |
| **Artigo/Notícia** | Resumir, Extrair key points |

## 💾 Backup e Restauração

### Exportar Configurações
1. **Acesse Configurações → Avançado**
2. **Clique em "Exportar Configurações"**
3. **Salve o arquivo JSON em local seguro**

### Importar Configurações
1. **Acesse Configurações → Avançado**
2. **Clique em "Importar Configurações"**
3. **Selecione o arquivo JSON de backup**
4. **Confirme a importação**

### Configurações em Nuvem (Opcional)
```javascript
{
  "sincronizacao": {
    "habilitada": false,  // Local por padrão
    "provedor": "none",   // Futuro: Google Drive, etc.
    "intervaloSinc": "manual",
    "criptografarBackup": true
  }
}
```

## 🔄 Reset e Troubleshooting

### Reset de Configurações
1. **Reset parcial**:
   - Configurações → Avançado → "Reset [categoria]"
   - Mantém outras configurações intactas

2. **Reset completo**:
   - Configurações → Avançado → "Reset Total"
   - Volta para configurações de fábrica
   - **Aviso**: Perde todas as personalizações

### Solução de Problemas Comuns
| Problema | Solução |
|----------|---------|
| Configurações não salvam | Limpar cache do WriteBee |
| Atalhos não funcionam | Verificar conflitos com outras extensões |
| Integrações não aparecem | Recarregar página, Verificar permissões |
| Performance ruim | Reduzir cache, Fechar abas extras |

### Logs de Diagnóstico
1. **Acesse Configurações → Avançado → Debug**
2. **Ative "Arquivo de Logs"**
3. **Reproduza o problema**
4. **Verifique logs em Configurações → Logs**

## 🎯 Configurações Recomendadas

### Para Máxima Produtividade
```javascript
// Copy-paste ready configuration
{
  "geral": {
    "manterSessaoAtiva": true,
    "notificacoesConclusao": true
  },
  "texto": {
    "idiomaRespostas": "portugues",
    "comprimentoPadrao": "medio",
    "formalidadePadrao": "profissional"
  },
  "atalhos": {
    "abrirPainel": "Ctrl+Shift+B",
    "resumirSelecao": "Alt+R"
  },
  "privacidade": {
    "manterHistorico": true,
    "tempoRetencaoHistorico": "30dias"
  }
}
```

### Para Máxima Privacidade
```javascript
{
  "geral": {
    "cacheAtivado": false,
    "limparCacheAutomaticamente": "aoFechar"
  },
  "privacidade": {
    "manterHistorico": false,
    "excluirHistoricoAutomaticamente": true,
    "criptografarCache": true
  },
  "debug": {
    "coletarMetricas": false,
    "reportarErros": false
  }
}
```

### Para Desenvolvedores
```javascript
{
  "geral": {
    "atualizacoesAutomaticas": true
  },
  "debug": {
    "nivelLog": "debug",
    "consoleDevTools": true,
    "testeAutomatico": true
  },
  "avancado": {
    "threadsIA": "4",
    "preCarregarModelos": true
  }
}
```

---

<div align="center">

## ⚙️ WriteBee Perfeitamente Configurado

Com estas configurações, você terá uma experiência personalizada e produtiva com o WriteBee.

**Próximos passos:**
1. [Aplique as configurações recomendadas](#-configurações-recomendadas)
2. [Teste em seu fluxo de trabalho](#-configurações-por-contexto)
3. [Ajuste conforme necessário](#-reset-e-troubleshooting)

**🐝 WriteBee - Configure uma vez, use para sempre**

</div>

---

*Última atualização: Janeiro 2024*  
*Para mais recursos, consulte a [documentação completa](../INDEX_PT.md)*