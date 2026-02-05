# 🔧 Instalação do WriteBee

Siga este guia passo a passo para instalar o WriteBee no seu Google Chrome.

## 📋 Pré-requisitos

### Requisitos Mínimos do Sistema
- **Google Chrome**: Versão 138 ou superior
- **Sistema Operacional**:
  - Windows 10 ou 11 (64-bit)
  - macOS 10.15 (Catalina) ou superior
  - Linux (distribuições modernas)
- **Memória RAM**: 8GB (recomendado para melhor performance)
- **Armazenamento**: 100MB de espaço livre

### Verifique sua Versão do Chrome
1. Abra o Google Chrome
2. Clique nos três pontos no canto superior direito → "Ajuda" → "Sobre o Google Chrome"
3. Verifique se a versão é **138 ou superior**

<div align="center">
  <img src="../imagenes/chrome_version.png" alt="Verificar versão do Chrome" width="400"/>
  <br/>
  <em>Menu "Sobre o Google Chrome"</em>
</div>

## 📥 Métodos de Instalação

### Método 1: Instalação a partir do Código Fonte (Recomendado para Desenvolvedores)

#### Passo 1: Obtenha o Código
```bash
# Clone o repositório
git clone https://github.com/seu-usuario/writebee.git

# Ou baixe o ZIP
# 1. Vá para https://github.com/seu-usuario/writebee
# 2. Clique em "Code" → "Download ZIP"
# 3. Extraia o arquivo ZIP
```

#### Passo 2: Acesse as Extensões do Chrome
1. Abra o Google Chrome
2. Digite na barra de endereços: `chrome://extensions/`
3. Ou vá em: Menu → "Mais ferramentas" → "Extensões"

#### Passo 3: Ative o Modo Desenvolvedor
1. No canto superior direito, ative o interruptor **"Modo do desenvolvedor"**
2. Novos botões aparecerão: "Carregar sem compactação", "Empacotar extensão", etc.

<div align="center">
  <img src="../imagenes/developer_mode.png" alt="Ativar modo desenvolvedor" width="500"/>
  <br/>
  <em>Ative o "Modo do desenvolvedor"</em>
</div>

#### Passo 4: Carregue a Extensão
1. Clique no botão **"Carregar sem compactação"**
2. Navegue até a pasta onde extraiu/clonou o WriteBee
3. Selecione a pasta **raiz** do projeto (contendo manifest.json)
4. Clique em "Selecionar pasta"

#### Passo 5: Confirmação
1. A extensão será carregada e aparecerá na lista
2. Você verá o ícone da abelha 🐝 na barra de extensões
3. Clique no ícone de "pino" para fixar a extensão na barra de ferramentas

### Método 2: Instalação via Chrome Web Store
*(Disponível em breve)*

1. Acesse a Chrome Web Store
2. Busque por "WriteBee"
3. Clique em "Adicionar ao Chrome"
4. Confirme a instalação

## ✅ Verificação da Instalação

### Teste Básico
1. **Ícone Visível**: Verifique se o ícone 🐝 aparece na barra de extensões
2. **Painel Lateral**: Clique no ícone → O painel lateral deve abrir
3. **Menu de Contexto**: Clique com botão direito em qualquer texto → Deve aparecer "WriteBee"

### Teste de Funcionalidade
1. Vá para qualquer página web com texto
2. Selecione um parágrafo de texto
3. Clique com o botão direito
4. Você deve ver opções como:
   - "WriteBee: Resumir"
   - "WriteBee: Traduzir"
   - "WriteBee: Reescrever"

<div align="center">
  <img src="../imagenes/context_menu.png" alt="Menu de contexto do WriteBee" width="300"/>
  <br/>
  <em>Menu de contexto após selecionar texto</em>
</div>

## ⚙️ Configuração Inicial

### Permissões Necessárias
Na primeira execução, o WriteBee pode solicitar permissões:

1. **Acesso a todas as páginas**: Para funcionar em qualquer site
2. **Armazenamento local**: Para salvar suas configurações e histórico
3. **Microfone**: Para funcionalidades de voz (opcional)
4. **Arquivos**: Para processar PDFs locais (opcional)

### Configurações Recomendadas
No painel lateral do WriteBee:

1. **Idioma Preferido**: Configure seu idioma principal
2. **Formato de Resposta**: Escolha entre breve/detalhado
3. **Histórico**: Ative para manter conversas anteriores
4. **Atalhos**: Configure atalhos de teclado personalizados

## 🔧 Solução de Problemas

### Problema: Extensão não aparece
**Solução**:
1. Recarregue a página (`chrome://extensions/`)
2. Verifique se o "Modo do desenvolvedor" está ativo
3. Tente recarregar a extensão (botão de atualizar na extensão)

### Problema: Menu de contexto não aparece
**Solução**:
1. Reinicie o Chrome completamente
2. Verifique se a extensão está ativa (ícone não cinza)
3. Teste em diferentes páginas web

### Problema: Funcionalidades de IA não funcionam
**Solução**:
1. Verifique sua versão do Chrome (deve ser 138+)
2. Certifique-se de ter conexão com internet (para download inicial de modelos)
3. Reinicie o Chrome

### Problema: Erro de permissões
**Solução**:
1. Vá para `chrome://extensions/`
2. Encontre o WriteBee
3. Clique em "Detalhes"
4. Verifique e ajuste as permissões

## 🗑️ Desinstalação

### Remover Temporariamente
1. Vá para `chrome://extensions/`
2. Desative o interruptor do WriteBee

### Remover Permanentemente
1. Vá para `chrome://extensions/`
2. Encontre o WriteBee
3. Clique em "Remover"
4. Confirme a remoção

## 🔄 Atualização

### Para Instalação via Código Fonte
```bash
# Navegue até a pasta do WriteBee
cd writebee

# Atualize o código
git pull origin main

# Recarregue a extensão no Chrome
# 1. Vá para chrome://extensions/
# 2. Clique no botão de atualizar no WriteBee
```

### Para Instalação via Chrome Web Store
Atualizações automáticas pelo Chrome Web Store.

## 📞 Suporte Técnico

Se encontrar problemas:

1. **Verifique os logs**: `chrome://extensions/` → WriteBee → "Erros"
2. **Consulte o FAQ**: [FAQ](faq.md)
3. **Reporte issues**: [GitHub Issues](https://github.com/seu-usuario/writebee/issues)
4. **Reinicie o Chrome**: Fecha completamente e reabre

---

<div align="center">

**✅ Instalação concluída! Agora você está pronto para usar o WriteBee.**

[Próximo: Primeiros Passos →](primeiros-passos.md)

</div>