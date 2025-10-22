# 🚀 Guia Completo de Uso dos Cursor Rules

## Índice

1. [Introdução](#introdução)
2. [O que são Cursor Rules?](#o-que-são-cursor-rules)
3. [Métodos de Aplicação](#métodos-de-aplicação)
4. [Exemplos Práticos](#exemplos-práticos)
5. [Personalização](#personalização)
6. [Troubleshooting](#troubleshooting)

---

## Introdução

Este guia fornece instruções detalhadas sobre como usar os Cursor Rules organizados neste repositório para melhorar sua experiência de desenvolvimento com o Cursor AI.

### Pré-requisitos

- Editor Cursor AI instalado ([download](https://cursor.sh/))
- Conhecimento básico de configuração de projetos
- (Opcional) Python 3.7+ para usar os scripts automatizados

---

## O que são Cursor Rules?

### Definição

Cursor Rules são arquivos de configuração especiais (`.cursorrules`) que instruem o Cursor AI sobre:

- 🎯 **Contexto do Projeto**: Tecnologias e frameworks usados
- 📋 **Padrões de Código**: Convenções e estilos preferidos
- 🛠️ **Melhores Práticas**: Guidelines específicas da tecnologia
- 🚫 **Restrições**: O que evitar ou não fazer

### Como Funcionam

Quando você abre um projeto com um arquivo `.cursorrules`:

1. O Cursor AI lê o arquivo na inicialização
2. Aplica o contexto em todas as sugestões de código
3. Segue as diretrizes especificadas
4. Gera código mais alinhado com suas necessidades

### Benefícios

✅ **Código Mais Consistente**: Mantém padrões em todo o projeto
✅ **Sugestões Melhores**: AI entende melhor o contexto do projeto
✅ **Menos Refatoração**: Código gerado já segue as best practices
✅ **Onboarding Rápido**: Novos desenvolvedores têm guidance imediato

---

## Métodos de Aplicação

### Método 1: Cópia Manual Simples

**Melhor para**: Projetos novos, uso pontual

#### Passo a Passo

1. **Navegue até a categoria desejada**
   ```
   cursorrules-organized/frameworks/
   ```

2. **Encontre o cursor rule apropriado**
   - Por exemplo: `nextjs-typescript.mdc`

3. **Abra o arquivo e copie todo o conteúdo**

4. **No seu projeto, crie o arquivo `.cursorrules`**
   ```bash
   # Na raiz do seu projeto
   touch .cursorrules
   ```

5. **Cole o conteúdo copiado**

6. **Reinicie o Cursor AI** (se necessário)

#### Exemplo Visual

```
Seu Projeto/
├── src/
├── public/
├── package.json
└── .cursorrules  ← Arquivo criado aqui
```

---

### Método 2: Script Automatizado

**Melhor para**: Múltiplos projetos, uso frequente

#### Instalação

1. **Navegue até a pasta do repositório**
   ```bash
   cd cursorrules-organized
   ```

2. **Script já incluído**: `aplicar_cursorrule.py`

#### Uso Básico

```bash
# Listar todas as categorias
python aplicar_cursorrule.py --list

# Listar cursor rules de uma categoria
python aplicar_cursorrule.py --list --categoria frameworks

# Aplicar um cursor rule
python aplicar_cursorrule.py --categoria frameworks --rule nextjs-typescript --destino /caminho/do/projeto
```

#### Opções Avançadas

```bash
# Mesclar com regras existentes
python aplicar_cursorrule.py --categoria linguagens --rule python-best-practices --merge

# Criar backup antes de aplicar
python aplicar_cursorrule.py --categoria frameworks --rule react-typescript --backup

# Aplicar no diretório atual
python aplicar_cursorrule.py --categoria testing --rule cypress-e2e --here
```

---

### Método 3: Extensão do Cursor

**Melhor para**: Usuários da extensão vscode-cursor-rules

#### Passo a Passo

1. **Instale a extensão**
   - Procure por `vscode-cursor-rules` no marketplace
   - Ou instale via comando:
     ```bash
     code --install-extension cursor-rules
     ```

2. **Abra a paleta de comandos**
   - Windows/Linux: `Ctrl + Shift + P`
   - macOS: `Cmd + Shift + P`

3. **Digite**: `Cursor Rules: Add .cursorrules`

4. **Navegue até este repositório e selecione o arquivo desejado**

5. **A extensão cria o arquivo automaticamente**

---

## Exemplos Práticos

### Exemplo 1: Projeto Next.js com TypeScript

#### Cenário

Você está iniciando um novo projeto Next.js 14 com TypeScript, Tailwind CSS e Supabase.

#### Solução

1. **Escolha o cursor rule apropriado**
   ```
   cursorrules-organized/frameworks/nextjs-typescript-tailwind.mdc
   ```

2. **Aplique no projeto**
   ```bash
   cd meu-projeto-nextjs
   cp ../cursorrules-organized/frameworks/nextjs-typescript-tailwind.mdc .cursorrules
   ```

3. **Teste**
   - Abra o Cursor AI
   - Peça para criar um componente: "Crie um componente Button com Tailwind"
   - Observe que o código gerado segue os padrões Next.js 14

---

### Exemplo 2: API FastAPI com Python

#### Cenário

Projeto backend em Python com FastAPI, focando em best practices e type hints.

#### Solução

1. **Cursor rule recomendado**
   ```
   cursorrules-organized/frameworks/python-fastapi-best-practices.mdc
   ```

2. **Aplicação via script**
   ```bash
   python aplicar_cursorrule.py \
     --categoria frameworks \
     --rule python-fastapi-best-practices \
     --destino ~/projetos/minha-api
   ```

3. **Resultado**
   - Sugestões de código com type hints completos
   - Estrutura de rotas seguindo convenções FastAPI
   - Tratamento de erros apropriado

---

### Exemplo 3: Testes E2E com Cypress

#### Cenário

Adicionar testes E2E a um projeto existente usando Cypress.

#### Solução

1. **Cursor rule específico para testes**
   ```
   cursorrules-organized/testing/cypress-e2e-testing.mdc
   ```

2. **Mesclagem com regras existentes**
   ```bash
   python aplicar_cursorrule.py \
     --categoria testing \
     --rule cypress-e2e-testing \
     --merge \
     --backup
   ```

3. **Benefício**
   - Mantém regras do framework principal
   - Adiciona convenções de testes
   - Backup automático das regras anteriores

---

### Exemplo 4: Desenvolvimento Mobile com React Native

#### Cenário

App mobile React Native com Expo e TypeScript.

#### Solução

1. **Cursor rule mobile**
   ```
   cursorrules-organized/mobile/react-native-expo.mdc
   ```

2. **Aplicação direta**
   ```bash
   cd meu-app-mobile
   cp ../cursorrules-organized/mobile/react-native-expo.mdc .cursorrules
   ```

3. **Personalização adicional**
   - Abra `.cursorrules`
   - Adicione regras específicas do seu projeto:
     ```
     ## Regras Personalizadas do Projeto
     
     - Use sempre styled-components para estilos
     - Mantenha navegação com React Navigation v6
     - Todos os ícones devem vir de @expo/vector-icons
     ```

---

## Personalização

### Combinando Múltiplos Cursor Rules

Você pode combinar regras de diferentes categorias para projetos complexos.

#### Exemplo: Full-Stack Next.js + Python

```bash
# 1. Comece com as regras do framework principal
cp cursorrules-organized/frameworks/nextjs-typescript.mdc .cursorrules

# 2. Adicione seção específica de backend
echo "\n## Backend Python\n" >> .cursorrules
cat cursorrules-organized/frameworks/python-fastapi-best-practices.mdc >> .cursorrules

# 3. Adicione regras de testes
echo "\n## Testing\n" >> .cursorrules
cat cursorrules-organized/testing/jest-unit-testing.mdc >> .cursorrules

# 4. Adicione best practices gerais
echo "\n## Best Practices\n" >> .cursorrules
cat cursorrules-organized/best-practices/code-guidelines.mdc >> .cursorrules
```

### Editando Cursor Rules

Os cursor rules são arquivos de texto, você pode editá-los livremente:

```markdown
# Exemplo de edição

## Adicionar nova regra
- Sempre use `const` ao invés de `let` quando possível

## Modificar regra existente
- ~~Use classes~~ Use hooks funcionais sempre que possível

## Adicionar contexto do projeto
- Este projeto usa MongoDB Atlas na cloud
- Timezone padrão: America/Sao_Paulo
- Idioma de comentários: Português
```

### Template de Regras Customizadas

```markdown
# .cursorrules - [Nome do Seu Projeto]

## Contexto do Projeto
- Tipo: [Web App / Mobile / API / etc]
- Stack: [Lista de tecnologias]
- Objetivo: [Descrição breve]

## Convenções de Código
- [Regra 1]
- [Regra 2]

## Estrutura de Pastas
```
src/
├── components/
├── services/
└── utils/
```

## Padrões de Nomenclatura
- Arquivos: kebab-case
- Componentes: PascalCase
- Funções: camelCase

## O que Evitar
- [Anti-padrão 1]
- [Anti-padrão 2]

## Bibliotecas Preferidas
- State Management: [sua escolha]
- HTTP Client: [sua escolha]
- Testes: [sua escolha]
```

---

## Troubleshooting

### Problema 1: Cursor AI não reconhece as regras

**Sintomas**: Sugestões não seguem o padrão especificado

**Soluções**:

1. ✅ Verifique se o arquivo está na raiz do projeto:
   ```bash
   ls -la .cursorrules
   ```

2. ✅ Reinicie o Cursor AI completamente

3. ✅ Verifique se o arquivo tem a extensão correta (sem `.txt` extra)

4. ✅ Teste com uma regra simples:
   ```markdown
   # Test Rules
   - Always use TypeScript
   ```

---

### Problema 2: Conflito entre múltiplas regras

**Sintomas**: Comportamento inconsistente do AI

**Soluções**:

1. ✅ Revise o arquivo `.cursorrules` em busca de contradições

2. ✅ Organize as regras por prioridade:
   ```markdown
   ## Regras Principais (Alta Prioridade)
   [...]
   
   ## Regras Secundárias
   [...]
   ```

3. ✅ Use comentários para desabilitar regras temporariamente:
   ```markdown
   <!-- 
   - Regra desabilitada temporariamente
   -->
   ```

---

### Problema 3: Cursor Rules muito genérico

**Sintomas**: Sugestões não específicas o suficiente

**Soluções**:

1. ✅ Adicione contexto específico do projeto

2. ✅ Inclua exemplos de código:
   ```markdown
   ## Exemplo de Componente Preferido
   ```typescript
   export const MyComponent = ({ title }: Props) => {
     return <div>{title}</div>
   }
   ```
   ```

3. ✅ Especifique versões de bibliotecas:
   ```markdown
   - Next.js 14.0.0 (App Router)
   - React 18.2.0
   ```

---

### Problema 4: Arquivo muito grande

**Sintomas**: Performance lenta do Cursor AI

**Soluções**:

1. ✅ Mantenha o arquivo focado (máximo 500 linhas)

2. ✅ Remova seções não utilizadas

3. ✅ Divida em múltiplos arquivos se necessário:
   ```bash
   .cursorrules        # Regras principais
   .cursorrules-test   # Regras de testes
   .cursorrules-style  # Regras de estilo
   ```

---

## Dicas Avançadas

### Dica 1: Cursor Rules por Ambiente

Crie regras diferentes para desenvolvimento e produção:

```bash
.cursorrules.dev    # Desenvolvimento
.cursorrules.prod   # Produção
```

Use um script para alternar:

```bash
#!/bin/bash
# switch-env.sh

if [ "$1" == "dev" ]; then
  cp .cursorrules.dev .cursorrules
elif [ "$1" == "prod" ]; then
  cp .cursorrules.prod .cursorrules
fi
```

### Dica 2: Controle de Versão

Adicione `.cursorrules` ao Git:

```bash
git add .cursorrules
git commit -m "Add cursor rules for project setup"
```

**Benefícios**:
- Time inteiro usa as mesmas regras
- Histórico de mudanças nas convenções
- Fácil rollback se necessário

### Dica 3: Documentação Inline

Use o próprio cursor rule como documentação:

```markdown
# .cursorrules

## Arquitetura
Este projeto segue Clean Architecture:
- Domain: Regras de negócio
- Application: Casos de uso
- Infrastructure: Implementações
- Presentation: UI/API

## Como adicionar uma nova feature
1. Criar entidade no Domain
2. Criar use case no Application
3. Implementar repository na Infrastructure
4. Expor via API na Presentation
```

---

## Recursos Adicionais

### Links Úteis

- 📚 [Documentação Oficial do Cursor](https://cursor.sh/docs)
- 🎯 [Awesome Cursor Rules Original](https://github.com/PatrickJS/awesome-cursorrules)
- 💬 [Comunidade no Discord](https://discord.gg/cursor)

### Exemplos de Projetos

Veja projetos reais usando cursor rules:

1. **E-commerce Next.js**: `examples/ecommerce/`
2. **API FastAPI**: `examples/api-backend/`
3. **Mobile React Native**: `examples/mobile-app/`

---

## Conclusão

Cursor Rules são ferramentas poderosas para melhorar a produtividade e qualidade do código. Com este guia, você deve estar pronto para:

✅ Escolher o cursor rule apropriado para seu projeto
✅ Aplicar usando o método mais conveniente
✅ Personalizar regras para suas necessidades
✅ Resolver problemas comuns

**Lembre-se**: Os cursor rules são iterativos. Comece com regras simples e vá refinando conforme o projeto evolui.

---

**Última atualização**: 22 de outubro de 2025
**Próximo**: [03-ESTRUTURA-DOS-ARQUIVOS.md](03-ESTRUTURA-DOS-ARQUIVOS.md)

