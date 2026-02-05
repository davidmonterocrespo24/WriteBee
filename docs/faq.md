# ❓ Perguntas Frequentes (FAQ)

Encontre respostas rápidas para as perguntas mais comuns sobre o WriteBee.

## 📋 Índice

### 🚀 Geral
- [O que é o WriteBee?](#o-que-é-o-writebee)
- [Quanto custa?](#quanto-custa)
- [Precisa de internet?](#precisa-de-internet)

### 🔧 Instalação e Configuração
- [Como instalar?](#como-instalar)
- [Não consigo ver o menu de contexto](#não-consigo-ver-o-menu-de-contexto)
- [WriteBee não aparece no Gmail/Outlook](#writebee-não-aparece-no-gmailoutlook)

### 🛡️ Privacidade e Segurança
- [Meus dados são seguros?](#meus-dados-são-seguros)
- [WriteBee coleta meus dados?](#writebee-coleta-meus-dados)
- [Funciona em modo anônimo?](#funciona-em-modo-anônimo)

### ⚡ Funcionalidades
- [Quais idiomas são suportados?](#quais-idiomas-são-suportados)
- [Como funciona o chat com PDFs?](#como-funciona-o-chat-com-pdfs)
- [Posso usar com arquivos grandes?](#posso-usar-com-arquivos-grandes)

### 🔧 Problemas Técnicos
- [WriteBee está lento](#writebee-está-lento)
- [Não consigo gravar áudio](#não-consigo-gravar-áudio)
- [OCR não funciona bem](#ocr-não-funciona-bem)

### 📱 Compatibilidade
- [Funciona em outros navegadores?](#funciona-em-outros-navegadores)
- [Precisa de hardware específico?](#precisa-de-hardware-específico)
- [Funciona no Chrome mobile?](#funciona-no-chrome-mobile)

---

## 🚀 Geral

### O que é o WriteBee?
WriteBee é uma extensão para Chrome que traz capacidades de Inteligência Artificial diretamente para seu navegador. A diferença principal é que **todo processamento ocorre localmente no seu dispositivo**, garantindo privacidade total.

### Quanto custa?
WriteBee é **completamente gratuito e open-source**. Não há planos de pagamento, assinaturas ou limites de uso.

### Precisa de internet?
**Para instalação e atualizações**: Sim, precisa de internet  
**Para uso normal**: Não! Após instalado, WriteBee funciona 100% offline  
**Exceção**: Download inicial de modelos de IA (apenas primeira execução)

---

## 🔧 Instalação e Configuração

### Como instalar?
1. Vá para `chrome://extensions/`
2. Ative "Modo do desenvolvedor" (canto superior direito)
3. Clique em "Carregar sem compactação"
4. Selecione a pasta do WriteBee
5. Fixe o ícone 🐝 na barra de extensões

[Guia detalhado de instalação →](instalacao.md)

### Não consigo ver o menu de contexto
**Soluções**:
1. Recarregue a página (F5)
2. Verifique se a extensão está ativa (ícone não cinza)
3. Tente em uma página diferente
4. Reinicie o Chrome completamente

### WriteBee não aparece no Gmail/Outlook
**Verifique**:
1. Está em `mail.google.com` (Gmail) ou `outlook.live.com` (Outlook)
2. A integração está ativa nas configurações do WriteBee
3. Não está usando app desktop (apenas versão web)
4. Recarregue a página após ativar integração

---

## 🛡️ Privacidade e Segurança

### Meus dados são seguros?
**Sim, 100% seguros**:
- Todo processamento ocorre localmente
- Nenhum dado é enviado para servidores
- Código open-source para auditoria
- Sem coleta de dados de uso

[Privacidade detalhada →](privacidade.md)

### WriteBee coleta meus dados?
**Não, nenhum dado é coletado**:
- Não há analytics ou telemetria
- Não rastreamos uso
- Não criamos perfis de usuário
- Histórico salvo apenas localmente (opcional)

### Funciona em modo anônimo?
**Sim**, WriteBee funciona normalmente em janelas anônimas do Chrome. Os dados são armazenados apenas para a sessão atual.

---

## ⚡ Funcionalidades

### Quais idiomas são suportados?
**Tradução e processamento**:
- Inglês, Espanhol, Francês, Alemão
- Português, Italiano, Chinês, Japonês
- Coreano, Russo, Árabe, Hindi
- E muitos outros

**Detecção automática**: WriteBee identifica o idioma original automaticamente.

### Como funciona o chat com PDFs?
1. Arraste e solte um PDF no painel lateral
2. Aguarde alguns segundos para processamento
3. Faça perguntas sobre o conteúdo
4. O sistema usa OCR se necessário para PDFs com imagens

**Limitações**: PDFs muito complexos (muitas imagens, fórmulas) podem ter processamento limitado.

### Posso usar com arquivos grandes?
**Sim, com algumas considerações**:

| Tipo de Arquivo | Limite Recomendado | Notas |
|-----------------|-------------------|-------|
| **Texto** | 50,000 caracteres | Divisão automática para textos maiores |
| **PDF** | 100 páginas | Processamento incremental |
| **Imagem** | 10MB | OCR pode ser mais lento |
| **Áudio** | 60 segundos | Limite por gravação |

Para arquivos maiores, o WriteBee usa processamento em partes.

---

## 🔧 Problemas Técnicos

### WriteBee está lento
**Possíveis causas e soluções**:

1. **Texto muito longo**: Aguarde, processamento hierárquico pode levar alguns segundos
2. **Muitas extensões**: Desative outras extensões para testar
3. **Hardware limitado**: WriteBee usa CPU/GPU para processamento de IA
4. **Chrome antigo**: Atualize para versão 138+

**Dica**: Textos curtos (até 1000 caracteres) são processados quase instantaneamente.

### Não consigo gravar áudio
**Solução passo a passo**:
1. Clique no ícone de microfone no painel lateral
2. Conceda permissão quando o Chrome solicitar
3. Se negou anteriormente:
   - Clique no ícone de cadeado na barra de endereços
   - Altere permissão de microfone para "Permitir"
   - Recarregue a página

**Nota**: Alguns sites (HTTPS necessários) têm políticas mais restritivas.

### OCR não funciona bem
**Melhore resultados**:
1. **Qualidade da imagem**: Use imagens nítidas com bom contraste
2. **Tamanho do texto**: Texto muito pequeno pode ser difícil
3. **Fonte simples**: Fontes decorativas são mais difíceis
4. **Fundo limpo**: Contraste claro entre texto e fundo

**Taxa de precisão típica**: 90-95% para imagens boas.

---

## 📱 Compatibilidade

### Funciona em outros navegadores?
**Atualmente**: Apenas Google Chrome  
**Motivo**: Usa APIs específicas do Chrome (`chrome.ai`)  
**Futuro**: Suporte para outros navegadores baseados em Chromium (Edge, Brave) está planejado

### Precisa de hardware específico?
**Requisitos mínimos**:
- CPU: Intel i5 / AMD Ryzen 5 ou equivalente
- RAM: 8GB (recomendado para melhor performance)
- Chrome: Versão 138 ou superior
- Sistema: Windows 10+, macOS 10.15+, Linux moderno

**Para melhor performance**:
- 16GB+ RAM
- CPU com suporte a instruções modernas
- GPU dedicada (opcional, ajuda em alguns processamentos)

### Funciona no Chrome mobile?
**Não atualmente**, pois:
1. APIs de IA do Chrome podem não estar disponíveis em mobile
2. Interface otimizada para desktop
3. Processamento local em mobile seria muito intensivo

**Alternativa**: Use no desktop e sincronize resultados via outros métodos.

---

## 🔄 Uso Avançado

### Posso personalizar os prompts?
**Sim**, de várias formas:

1. **Biblioteca de Prompts**: Salve seus prompts favoritos
2. **Modificação direta**: Edite prompts antes de enviar
3. **Contexto adicional**: Adicione instruções específicas

### Como funciona o motor RAG?
**Em termos simples**:
1. Divide conteúdo em pedaços menores
2. Converte para representação numérica
3. Encontra pedaços relevantes para sua pergunta
4. Usa contexto encontrado para gerar resposta

**Tudo 100% local** usando TF-IDF e similaridade de cosseno.

### Posso treinar o WriteBee com meus dados?
**Não no sentido tradicional**, pois:
- Modelos de IA são fixos (fornecidos pelo Chrome)
- Processamento é estritamente local
- Não há capacidade de fine-tuning

**Alternativa**: Use a biblioteca de prompts para criar templates personalizados.

---

## 🗑️ Gerenciamento

### Como desinstalar?
1. Vá para `chrome://extensions/`
2. Encontre WriteBee
3. Clique em "Remover"
4. Confirme a remoção

**Nota**: Todos os dados locais serão apagados.

### Como fazer backup dos meus dados?
**Atualmente**: Copie manualmente do painel lateral  
**Em breve**: Funcionalidade de exportação

**Dados que podem ser perdidos**:
- Histórico de conversas
- Biblioteca de prompts
- Configurações personalizadas

### Como atualizar?
**Instalação manual**:
```bash
cd pasta-do-writebee
git pull origin main
```

**Depois**: Recarregue a extensão em `chrome://extensions/`

**Chrome Web Store**: Atualizações automáticas (quando disponível)

---

## 🤝 Suporte

### Onde reportar bugs?
1. **GitHub Issues**: [github.com/seu-usuario/writebee/issues](https://github.com/seu-usuario/writebee/issues)
2. **Inclua**: Versão do Chrome, sistema operacional, passos para reproduzir
3. **Screenshots**: Ajudam muito!

### Como sugerir novas funcionalidades?
1. Crie uma issue no GitHub com tag "feature request"
2. Descreva o caso de uso
3. Explique os benefícios esperados

### Posso contribuir com código?
**Sim!** WriteBee é open-source:
1. Fork o repositório
2. Crie uma branch para sua feature
3. Envie um Pull Request
4. Siga as diretrizes de contribuição

[Contribuindo →](contribuindo.md)

---

## 📚 Recursos Adicionais

### Documentação Completa
- [Introdução](introducao.md) - Visão geral
- [Instalação](instalacao.md) - Guia detalhado
- [Primeiros Passos](primeiros-passos.md) - Tutorial prático
- [Funcionalidades](funcionalidades.md) - Todas as capacidades
- [Integrações](integracoes.md) - Plataformas suportadas
- [Privacidade](privacidade.md) - Segurança e dados

### Comunidade
- **GitHub**: Discussões, issues, contribuições
- **Exemplos de uso**: Casos reais da comunidade
- **Dicas e truques**: Compartilhamento de workflows

### Aprendizado
- **Tutoriais em vídeo**: (Em breve)
- **Webinars**: (Em breve)
- **Documentação técnica**: Para desenvolvedores

---

## ❓ Não encontrou sua pergunta?

### Entre em contato:
1. **GitHub Issues**: Para problemas técnicos
2. **Email**: suporte@writebee.com (exemplo)
3. **Documentação**: Revise os guias completos

### Antes de contactar:
- Verifique se está na versão mais recente
- Tente recarregar a página
- Teste em modo anônimo
- Desative outras extensões temporariamente

---

<div align="center">

**🐝 Ainda com dúvidas? Consulte a documentação completa!**

[Voltar para Documentação Principal →](../docs/README.md)

</div>