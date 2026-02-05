# 🔒 Privacidade e Segurança

WriteBee foi projetado com privacidade como prioridade máxima. Entenda como seus dados são protegidos.

## 🛡️ Princípios de Privacidade

### 1. 100% Processamento Local
**Nenhum dado sai do seu dispositivo**
- Todo processamento de IA ocorre localmente usando Chrome AI API
- Nenhum texto, imagem ou áudio é enviado para servidores externos
- Mesmo para funcionalidades complexas como chat RAG, tudo roda no seu computador

### 2. Sem Coleta de Dados
**Não coletamos nada sobre você**
- Sem analytics, telemetria ou rastreamento
- Sem coleta de dados de uso
- Sem perfis de usuário
- Sem compartilhamento com terceiros

### 3. Transparência Total
**Código aberto para auditoria**
- Todo o código está disponível publicamente
- Qualquer um pode verificar como funciona
- Comunidade pode auditar segurança

### 4. Controle do Usuário
**Você tem controle total**
- Histórico salvo apenas localmente
- Pode apagar dados a qualquer momento
- Configurações transparentes

## 🔐 Como Funciona a Privacidade

### Arquitetura Local
```
Seu Dispositivo → Chrome → WriteBee → Resultados
        ↑              ↑          ↑
    Processamento   Navegador   Extensão
        Local        Chrome     Local
        ↓              ↓          ↓
    Nenhum dado     Nenhum     Nenhum dado
    para nuvem     tracking    compartilhado
```

### Comparação com Alternativas

| Aspecto | WriteBee | Alternativas Baseadas em Cloud |
|---------|----------|--------------------------------|
| **Localização de dados** | ✅ Seu dispositivo | ❌ Servidores externos |
| **Processamento** | ✅ 100% local | ❌ Na nuvem |
| **Rastreamento** | ✅ Nenhum | ⚠️ Analytics, telemetria |
| **Compartilhamento** | ✅ Nunca | ⚠️ Com parceiros/afiliados |
| **Retenção de dados** | ✅ Seu controle | ❌ Políticas da empresa |

## 📊 O que é Armazenado Localmente

### Dados que WriteBee Pode Armazenar (Opcional)

#### 1. Histórico de Conversas
- **O que**: Suas perguntas e respostas do chat
- **Onde**: `chrome.storage.local` (apenas no seu dispositivo)
- **Por que**: Para referência futura, continuidade de conversa
- **Controle**: Pode desativar nas configurações

#### 2. Configurações do Usuário
- **O que**: Preferências de idioma, formato, etc.
- **Onde**: `chrome.storage.local`
- **Por que**: Para personalizar sua experiência
- **Controle**: Ajustável a qualquer momento

#### 3. Biblioteca de Prompts
- **O que**: Seus prompts favoritos salvos
- **Onde**: `chrome.storage.local`
- **Por que**: Para reutilização rápida
- **Controle**: Pode apagar individualmente

#### 4. Cache Temporário
- **O que**: Dados de página para chat RAG
- **Onde**: Memória RAM (temporário)
- **Por que**: Para funcionalidade de chat em tempo real
- **Controle**: Limpo ao fechar a página

### Dados que WriteBee NUNCA Armazena

#### ❌ Dados Pessoais Sensíveis
- Senhas, números de cartão, informações financeiras
- Documentos de identificação
- Dados médicos ou de saúde

#### ❌ Conteúdo de Comunicações Privadas
- Emails completos (apenas processamento temporário)
- Mensagens privadas de chat
- Conteúdo de documentos confidenciais

#### ❌ Metadados de Uso
- Quais sites você visita
- Quanto tempo usa cada funcionalidade
- Padrões de comportamento

## 🔧 Controle de Dados

### Como Gerenciar Seus Dados

#### Limpar Histórico
1. Abra o painel lateral do WriteBee
2. Vá para Configurações ⚙️
3. Clique em "Privacidade"
4. Selecione "Limpar histórico de conversas"
5. Confirme a ação

#### Desativar Armazenamento
1. Nas Configurações → Privacidade
2. Desative "Manter histórico de conversas"
3. As conversas não serão mais salvas

#### Exportar Seus Dados (Em Breve)
- Exportar histórico como texto
- Exportar biblioteca de prompts
- Backup local dos seus dados

#### Apagar Tudo
1. Desinstale a extensão
2. Todos os dados locais serão removidos
3. Ou use "Limpar todos os dados" nas configurações

### Permissões do Chrome

#### Permissões Necessárias
WriteBee solicita apenas as permissões necessárias:

1. **`activeTab`**: Acessar a aba atual para processar conteúdo
2. **`scripting`**: Injetar funcionalidades nas páginas
3. **`storage`**: Salvar suas configurações localmente
4. **`contextMenus`**: Adicionar opções ao menu de contexto
5. **`sidePanel`**: Mostrar o painel lateral

#### Permissões Opcionais
Algumas funcionalidades requerem permissões adicionais:

1. **Microfone**: Para comandos de voz (solicitado apenas quando usado)
2. **Arquivos**: Para processar PDFs locais (solicitado apenas quando usado)

#### Como Verificar Permissões
1. Vá para `chrome://extensions/`
2. Encontre WriteBee
3. Clique em "Detalhes"
4. Veja "Permissões do site"

## 🔍 Auditoria de Segurança

### Código Aberto
- **Repositório público**: [github.com/seu-usuario/writebee](https://github.com/seu-usuario/writebee)
- **Licença MIT**: Uso, modificação, distribuição livre
- **Issues públicas**: Problemas de segurança reportados publicamente

### Análise de Código
O código do WriteBee é projetado para ser:

1. **Minimalista**: Apenas o necessário para funcionalidades
2. **Transparente**: Fácil de entender e auditar
3. **Sem dependências obscuras**: Bibliotecas conhecidas e auditadas
4. **Sem chamadas externas**: Exceto para APIs do Chrome

### Verificação de Comunicação
WriteBee **não faz**:
- Chamadas HTTP/HTTPS para servidores externos
- WebSockets para serviços de terceiros
- Upload de dados para qualquer lugar
- Download de conteúdo não solicitado

## ⚠️ Limitações e Considerações

### Contexto do Navegador
- WriteBee opera dentro do sandbox do Chrome
- Segue as políticas de segurança do Chrome
- Não pode acessar dados fora do navegador

### Dados em Trânsito
- Como não há comunicação externa, não há dados em trânsito
- Tudo permanece dentro do processo do Chrome no seu dispositivo

### Backup e Sincronização
- **Sem backup na nuvem**: Seus dados não são sincronizados
- **Responsabilidade local**: Backup é sua responsabilidade
- **Multi-dispositivo**: Precisa instalar separadamente em cada dispositivo

## 🛡️ Melhores Práticas de Segurança

### Para Todos os Usuários
1. **Mantenha o Chrome atualizado**: Segurança mais recente
2. **Use WriteBee apenas em dispositivos confiáveis**
3. **Revise permissões periodicamente**
4. **Limpe histórico regularmente** se usar dispositivos compartilhados

### Para Usuários Corporativos
1. **Audite o código** antes de implantar
2. **Configure políticas** de uso apropriadas
3. **Eduque usuários** sobre funcionalidades
4. **Monitore atualizações** da extensão

### Para Desenvolvedores
1. **Revise o código-fonte** antes de contribuir
2. **Reporte vulnerabilidades** responsavelmente
3. **Siga práticas seguras** de desenvolvimento
4. **Documente mudanças** que afetam privacidade

## ❓ Perguntas Frequentes sobre Privacidade

### Q: WriteBee coleta meus dados de navegação?
**A**: Não. WriteBee não tem capacidade de rastrear quais sites você visita. Só processa conteúdo quando você ativamente usa as funcionalidades.

### Q: Meus emails são enviados para servidores?
**A**: Não. Quando você usa WriteBee no Gmail/Outlook, o processamento ocorre localmente. O conteúdo do email nunca deixa seu dispositivo.

### Q: Posso usar WriteBee com documentos confidenciais?
**A**: Sim. Como todo processamento é local, documentos confidenciais permanecem no seu dispositivo. No entanto, sempre pratique cautela com informações extremamente sensíveis.

### Q: Como sei que não há backdoors?
**A**: O código é open source. Qualquer um pode auditar. Além disso, WriteBee não faz chamadas de rede, então não há como dados vazarem mesmo se houvesse backdoors.

### Q: E se eu compartilhar meu computador?
**A**: Configure perfis separados no Chrome. Cada perfil tem armazenamento local separado. Ou limpe o histórico do WriteBee após uso.

### Q: WriteBee funciona em modo anônimo?
**A**: Sim. WriteBee funciona normalmente em janelas anônimas do Chrome. Os dados são armazenados apenas para a sessão atual.

### Q: Posso desativar completamente o armazenamento?
**A**: Sim. Nas configurações, desative "Manter histórico". Nenhum dado será salvo permanentemente.

## 🔄 Atualizações e Segurança

### Processo de Atualização
1. **Verificação**: Cada atualização é revisada pela comunidade
2. **Transparência**: Changelog detalha todas as mudanças
3. **Controle**: Você decide quando atualizar

### Reportar Problemas de Segurança
Se encontrar vulnerabilidades:

1. **Não reporte publicamente** inicialmente
2. **Use email seguro**: security@writebee.com
3. **Descreva detalhadamente** o problema
4. **Aguarde resposta** antes de divulgar

### Histórico de Segurança
- **Nenhum incidente reportado** até o momento
- **Auditorias regulares** pela comunidade
- **Resposta rápida** a preocupações

## 📜 Conformidade e Regulamentos

### GDPR (Europa)
- **Direito ao esquecimento**: Limpe seus dados quando quiser
- **Consentimento**: Permissões claras e opcionais
- **Transparência**: Esta documentação explica tudo

### CCPA/CPRA (Califórnia)
- **Não venda dados**: WriteBee não vende dados (não coleta para começar)
- **Direitos do consumidor**: Controle total sobre seus dados
- **Transparência**: Política clara de privacidade

### LGPD (Brasil)
- **Finalidade específica**: Processamento local para funcionalidades
- **Necessidade**: Apenas dados necessários para funcionalidades
- **Controle**: Gerenciamento fácil de dados

## 📞 Contato sobre Privacidade

### Dúvidas ou Preocupações
- **Email**: privacy@writebee.com
- **GitHub Issues**: [github.com/seu-usuario/writebee/issues](https://github.com/seu-usuario/writebee/issues)
- **Documentação**: Esta página e arquivos relacionados

### Reportar Violações
Se acredita que sua privacidade foi violada:

1. **Documente** o ocorrido
2. **Capture** evidências (screenshots, logs)
3. **Entre em contato** imediatamente
4. **Considere** desinstalar temporariamente

---

<div align="center">

**🛡️ WriteBee: IA Poderosa, Privacidade Total**

*Última atualização: Janeiro 2024*

[Próximo: Arquitetura Técnica →](arquitetura.md)

</div>