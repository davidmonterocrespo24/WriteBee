# 🤝 Contribuindo para o WriteBee

Adoramos contribuições da comunidade! Este guia explica como você pode ajudar a melhorar o WriteBee.

## 📋 Índice

- [Código de Conduta](#código-de-conduta)
- [Como Posso Ajudar?](#como-posso-ajudar)
- [Reportando Bugs](#reportando-bugs)
- [Sugerindo Funcionalidades](#sugerindo-funcionalidades)
- [Desenvolvimento](#desenvolvimento)
- [Traduções](#traduções)
- [Documentação](#documentação)
- [Testes](#testes)
- [Pull Requests](#pull-requests)
- [Licença](#licença)

## 📜 Código de Conduta

### Nosso Compromisso
No interesse de promover um ambiente aberto e acolhedor, nós, como contribuidores e mantenedores, nos comprometemos a fazer da participação em nosso projeto uma experiência livre de assédio para todos, independentemente de:

- Idade, tamanho corporal, deficiência, etnia, identidade e expressão de gênero
- Nível de experiência, nacionalidade, aparência pessoal, raça, religião
- Identidade ou orientação sexual

### Nossos Padrões
Exemplos de comportamento que contribuem para criar um ambiente positivo:

- Uso de linguagem acolhedora e inclusiva
- Respeito por diferentes pontos de vista e experiências
- Aceitação graciosa de críticas construtivas
- Foco no que é melhor para a comunidade
- Mostrar empatia com outros membros da comunidade

Exemplos de comportamento inaceitável:

- Uso de linguagem ou imagens sexualizadas
- Atenção sexual indesejada ou avanços
- Trolling, comentários insultuosos/derrogatórios
- Assédio público ou privado
- Publicar informações privadas de outros sem permissão
- Outra conduta que poderia ser considerada inadequada

### Aplicação
Comportamento inaceitável não será tolerado. Mantenedores do projeto têm o direito de remover, editar ou rejeitar contribuições que não estejam alinhadas com este Código de Conduta.

## 🎯 Como Posso Ajudar?

### Para Não-Desenvolvedores
1. **Reportar bugs** que encontrar
2. **Sugerir melhorias** e novas funcionalidades
3. **Ajudar com traduções** para outros idiomas
4. **Melhorar documentação** (corrigir erros, adicionar exemplos)
5. **Ajudar outros usuários** nas discussões
6. **Espalhar a palavra** sobre o WriteBee

### Para Desenvolvedores
1. **Corrigir bugs** existentes
2. **Implementar funcionalidades** do roadmap
3. **Melhorar performance** e otimização
4. **Adicionar testes** para aumentar cobertura
5. **Revisar código** de outros contribuidores
6. **Melhorar infraestrutura** de desenvolvimento

### Para Designers
1. **Melhorar interface** do usuário
2. **Criar novos ícones** e elementos visuais
3. **Otimizar experiência** do usuário
4. **Criar mockups** para novas funcionalidades
5. **Melhorar acessibilidade**

## 🐛 Reportando Bugs

### Antes de Reportar
1. **Verifique se já foi reportado** nas [issues do GitHub](https://github.com/seu-usuario/writebee/issues)
2. **Teste na versão mais recente** do WriteBee
3. **Tente reproduzir** o problema em modo anônimo do Chrome

### Template de Report de Bug
```markdown
## Descrição do Bug
[Descrição clara e concisa do que é o bug]

## Passos para Reproduzir
1. Vá para '...'
2. Clique em '....'
3. Role até '....'
4. Veja o erro

## Comportamento Esperado
[O que você esperava que acontecesse]

## Comportamento Atual
[O que realmente aconteceu]

## Screenshots
[Se aplicável, adicione screenshots]

## Ambiente
- **WriteBee Version**: [ex: 1.2.0]
- **Chrome Version**: [ex: 120.0.6099.110]
- **OS**: [ex: Windows 11, macOS 14.0, Ubuntu 22.04]
- **Outras Extensões**: [Liste extensões relevantes]

## Informações Adicionais
[Qualquer outra informação que possa ajudar]
```

### Severidade dos Bugs
- **Crítico**: Quebra funcionalidade principal, segurança
- **Alta**: Funcionalidade importante não funciona
- **Média**: Problema menor, workaround disponível
- **Baixa**: Pequeno bug visual, typo

## 💡 Sugerindo Funcionalidades

### Antes de Sugerir
1. **Verifique o roadmap** para ver se já está planejado
2. **Pesquise issues existentes** para ideias similares
3. **Considere o escopo** - WriteBee foca em IA local

### Template de Sugestão
```markdown
## Problema/Necessidade
[Qual problema você está tentando resolver?]

## Solução Proposta
[Como você imagina que esta funcionalidade funcionaria?]

## Alternativas Consideradas
[Quais outras soluções você considerou?]

## Benefícios Esperados
[Como isso melhoraria o WriteBee?]

## Exemplos de Uso
[Exemplos concretos de como seria usado]

## Impacto Técnico
[Estimativa de complexidade de implementação]

## Links/Referências
[Links para funcionalidades similares em outros produtos]
```

### Critérios para Aceitação
- **Alinhamento com visão**: Privacidade local, IA no navegador
- **Demanda da comunidade**: Múltiplos usuários pedindo similar
- **Viabilidade técnica**: Possível com APIs do Chrome disponíveis
- **Recursos disponíveis**: Tempo/voluntários para implementar

## 💻 Desenvolvimento

### Pré-requisitos
- **Node.js** 18+ (apenas para ferramentas de desenvolvimento)
- **Google Chrome** 138+
- **Git** para controle de versão

### Configuração do Ambiente

#### 1. Clone o Repositório
```bash
git clone https://github.com/seu-usuario/writebee.git
cd writebee
```

#### 2. Instale Ferramentas de Desenvolvimento
```bash
npm install
```

#### 3. Carregue no Chrome
1. Abra `chrome://extensions/`
2. Ative "Modo do desenvolvedor"
3. Clique em "Carregar sem compactação"
4. Selecione a pasta do projeto

#### 4. Desenvolvimento
```bash
# Monitorar mudanças (opcional)
npm run dev

# Construir para produção
npm run build

# Verificar linting
npm run lint
```

### Estrutura do Projeto
```
writebee/
├── manifest.json          # Configuração da extensão
├── background.js         # Service worker
├── content.js           # Script principal
├── side_panel.html      # Interface do painel
├── side_panel.js        # Lógica do painel
├── modules/             # Módulos de funcionalidade
│   ├── ai.js           # Núcleo de IA
│   ├── ragEngine.js    # Motor RAG
│   ├── gmail.js        # Integração Gmail
│   └── ...             # 30+ outros módulos
├── docs/               # Documentação
├── tests/              # Testes
├── package.json        # Dependências Node.js
└── README.md           # Documentação principal
```

### Convenções de Código

#### JavaScript
```javascript
// Use ES6+ features
const functionName = (param) => {
  // Comentários em inglês
  return result;
};

// Nomeclatura
class ClassName {}        // PascalCase para classes
const variableName = {};  // camelCase para variáveis
const CONSTANT_NAME = 1;  // UPPER_SNAKE_CASE para constantes

// Documentação JSDoc
/**
 * Função que faz algo útil
 * @param {string} input - Descrição do parâmetro
 * @returns {string} Descrição do retorno
 */
function usefulFunction(input) {
  return input.toUpperCase();
}
```

#### HTML/CSS
```html
<!-- Use semantic HTML -->
<section class="component-name">
  <h2>Título Descritivo</h2>
</section>
```

```css
/* BEM naming convention */
.component-name {}
.component-name__element {}
.component-name--modifier {}
```

### Testando Mudanças
1. **Teste manualmente** no Chrome
2. **Verifique em múltiplos sites** (Gmail, YouTube, etc.)
3. **Teste em modo anônimo**
4. **Verifique performance** com textos longos
5. **Teste em diferentes idiomas**

## 🌍 Traduções

### Idiomas Atualmente Suportados
- Inglês (en) - Completo
- Português (pt) - Em progresso
- Espanhol (es) - Parcial
- Outros - Precisa de ajuda

### Como Contribuir com Traduções

#### 1. Interface do Usuário
```json
// Arquivo de tradução exemplo
{
  "ui": {
    "summarize": "Resumir",
    "translate": "Traduzir",
    "rewrite": "Reescrever"
  },
  "errors": {
    "noTextSelected": "Nenhum texto selecionado"
  }
}
```

#### 2. Documentação
- Traduza arquivos em `/docs/`
- Mantenha formatação Markdown
- Verifique links e referências

#### 3. Conteúdo Gerado
- Sugira melhorias em prompts para seu idioma
- Ajude com exemplos culturalmente relevantes

### Diretrizes de Tradução
- **Mantenha tom**: Profissional mas amigável
- **Consistência**: Use mesma terminologia
- **Contexto**: Considere como será usado
- **Localização**: Adapte para cultura local quando apropriado

## 📚 Documentação

### Áreas que Precisam de Ajuda
1. **Exemplos práticos** de uso
2. **Tutoriais passo a passo**
3. **Solução de problemas** comum
4. **API documentation** para desenvolvedores
5. **Traduções** para outros idiomas

### Diretrizes de Documentação
- **Clareza**: Escreva para iniciantes
- **Exemplos**: Inclua exemplos de código/uso
- **Imagens**: Screenshots quando útil
- **Links**: Referencie outras partes da documentação
- **Atualização**: Mantenha atualizado com código

### Formatos Suportados
- **Markdown** (.md) - Para documentação geral
- **JSDoc** - Para documentação de código
- **JSON** - Para arquivos de configuração/tradução

## 🧪 Testes

### Tipos de Testes
1. **Testes unitários** - Funções individuais
2. **Testes de integração** - Módulos trabalhando juntos
3. **Testes end-to-end** - Fluxos completos do usuário
4. **Testes de performance** - Velocidade e uso de recursos

### Executando Testes
```bash
# Testes unitários
npm test

# Testes com cobertura
npm run test:coverage

# Testes end-to-end
npm run test:e2e
```

### Escrevendo Testes
```javascript
// Exemplo de teste
describe('summarize function', () => {
  it('should summarize text correctly', () => {
    const input = 'Texto longo aqui...';
    const result = summarize(input);
    expect(result.length).toBeLessThan(input.length);
    expect(result).toContain('principais pontos');
  });

  it('should handle empty input', () => {
    expect(() => summarize('')).toThrow('No text provided');
  });
});
```

## 🔀 Pull Requests

### Processo de PR
1. **Fork** o repositório
2. **Crie branch** para sua feature (`git checkout -b feature/AmazingFeature`)
3. **Commit** suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. **Push** para a branch (`git push origin feature/AmazingFeature`)
5. **Abra Pull Request**

### Checklist do PR
- [ ] Código segue convenções do projeto
- [ ] Testes adicionados/atualizados
- [ ] Documentação atualizada
- [ ] Não quebra funcionalidades existentes
- [ ] Testado em múltiplos sites
- [ ] Screenshots para mudanças de UI

### Revisão de Código
- **Dois revisores** necessários para merge
- **Feedback construtivo** é esperado
- **Discussão aberta** sobre abordagens
- **Respeito** por tempo e esforço dos contribuidores

## 📄 Licença

### Para Contribuidores
Ao contribuir, você concorda que suas contribuições serão licenciadas sob a **Licença MIT**.

### Direitos Autorais
- Você mantém os direitos autorais do seu código
- Você concede licença perpétua para uso no WriteBee
- Suas contribuições serão creditadas no changelog

### Atribuição
Contribuidores serão listados em:
1. Arquivo CONTRIBUTORS.md
2. Changelog das versões
3. Site/documentação quando apropriado

## 🏆 Reconhecimento

### Níveis de Contribuição
- **Iniciante**: Primeiro PR, pequenas correções
- **Contribuidor**: Múltiplas contribuições valiosas
- **Mantenedor**: Responsabilidade por áreas específicas
- **Core Team**: Tomada de decisão do projeto

### Benefícios para Contribuidores
- **Experiência prática** com extensões Chrome modernas
- **Networking** com outros desenvolvedores
- **Portfólio** de contribuições open-source
- **Influência** na direção do projeto
- **Swag** (em planejamento) para contribuidores ativos

## ❓ Dúvidas?

### Onde Pedir Ajuda
1. **Issues do GitHub** - Para discussões técnicas
2. **Documentação** - Guias e tutoriais
3. **Comunidade** - Outros contribuidores

### Primeiros Passos Recomendados
1. **Comece pequeno**: Corrija um typo, melhore documentação
2. **Escolha issue "good first issue"**
3. **Peça ajuda** se ficar preso
4. **Comemore** sua primeira contribuição!

### Mentoria
Contribuidores experientes estão disponíveis para:
- Revisar seu primeiro PR
- Explicar arquitetura do projeto
- Ajudar com problemas técnicos
- Guiar no processo de contribuição

---

<div align="center">

**🎉 Obrigado por considerar contribuir para o WriteBee!**

Juntos, podemos criar ferramentas de IA melhores, mais privadas e acessíveis para todos.

[Comece a Contribuir →](https://github.com/seu-usuario/writebee)

</div>