# 📚 Cursor Rules Organizados

> Coleção completa e organizada de Cursor Rules para diversos frameworks, linguagens e ferramentas

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0](https://img.shields.io/badge/License-CC0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

## 📖 Sobre

Este repositório contém uma coleção curada e organizada de **Cursor Rules** (`.cursorrules`) do projeto [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules), reorganizados em categorias intuitivas para facilitar o uso em seus projetos.

Os Cursor Rules são arquivos de configuração que personalizam o comportamento do editor Cursor AI, fornecendo contexto específico sobre frameworks, linguagens e melhores práticas para melhorar a qualidade das sugestões de código.

## 🎯 Por Que Usar?

- ✅ **Organização Intuitiva**: Arquivos categorizados por tecnologia e propósito
- ✅ **Fácil de Encontrar**: Índice completo com 176 cursor rules
- ✅ **Pronto para Usar**: Copie e cole diretamente em seus projetos
- ✅ **Melhores Práticas**: Regras curadas da comunidade
- ✅ **Sempre Atualizado**: Baseado no repositório awesome-cursorrules

## 📋 Índice de Categorias

- [💻 Linguagens de Programação](#linguagens) (32 rules)
- [🚀 Frameworks e Bibliotecas](#frameworks) (74 rules)
- [📱 Desenvolvimento Mobile](#mobile) (3 rules)
- [⚙️ Backend e APIs](#backend) (3 rules)
- [⛓️ Blockchain e Web3](#blockchain) (2 rules)
- [🔧 DevOps e Infraestrutura](#devops) (2 rules)
- [✨ Melhores Práticas](#best-practices) (5 rules)
- [🛠️ Ferramentas e Utilitários](#ferramentas) (15 rules)

## 🚀 Como Usar

### Método 1: Cópia Manual

1. Navegue até a categoria desejada neste repositório
2. Encontre o cursor rule específico para sua tecnologia
3. Copie o conteúdo do arquivo
4. Crie um arquivo `.cursorrules` na raiz do seu projeto
5. Cole o conteúdo copiado

### Método 2: Script Automatizado

Use o script `aplicar_cursorrule.py` incluído neste repositório:

```bash
# Listar todas as categorias disponíveis
python aplicar_cursorrule.py --list

# Aplicar um cursor rule específico
python aplicar_cursorrule.py --categoria linguagens --rule python-best-practices

# Aplicar e mesclar com regras existentes
python aplicar_cursorrule.py --categoria frameworks --rule nextjs-typescript --merge
```

### Método 3: Usando a Extensão do Cursor

1. Instale a extensão `vscode-cursor-rules`
2. Abra a paleta de comandos (Cmd+Shift+P ou Ctrl+Shift+P)
3. Digite `Cursor Rules: Add .cursorrules`
4. Selecione o arquivo desejado desta coleção

## 📚 Categorias e Rules Disponíveis


---

### ⚙️ Backend e APIs

**Configurações para desenvolvimento de APIs REST, GraphQL, autenticação, bancos de dados e serviços backend.**

📁 **3 cursor rules disponíveis**

| Nome | Arquivo |
|------|--------|
| Nodejs Mongodb Tutorial | [nodejs-mongodb-tutorial.mdc](backend\nodejs-mongodb-tutorial.mdc) |
| Plasticode Telegram Api | [plasticode-telegram-api.mdc](backend\plasticode-telegram-api.mdc) |
| Py Fast Api | [py-fast-api.mdc](backend\py-fast-api.mdc) |

---

### ✨ Melhores Práticas

**Padrões de código, princípios SOLID, DRY, convenções Git, qualidade de código e otimizações gerais.**

📁 **5 cursor rules disponíveis**

| Nome | Arquivo |
|------|--------|
| Code Guidelines | [code-guidelines.mdc](best-practices\code-guidelines.mdc) |
| Es Module Nodejs Guidelines | [es-module-nodejs-guidelines.mdc](best-practices\es-module-nodejs-guidelines.mdc) |
| Github Code Quality | [github-code-quality.mdc](best-practices\github-code-quality.mdc) |
| Optimize Dry Solid Principlespt F | [optimize-dry-solid-principlespt-f.mdc](best-practices\optimize-dry-solid-principlespt-f.mdc) |
| Web App Optimization | [web-app-optimization.mdc](best-practices\web-app-optimization.mdc) |

---

### ⛓️ Blockchain e Web3

**Desenvolvimento de contratos inteligentes com Solidity, Foundry, Hardhat e outras tecnologias blockchain.**

📁 **2 cursor rules disponíveis**

| Nome | Arquivo |
|------|--------|
| Optimize Rell Blockchain Codept F | [optimize-rell-blockchain-codept-f.mdc](blockchain\optimize-rell-blockchain-codept-f.mdc) |
| Solidity Hardhat | [solidity-hardhat.mdc](blockchain\solidity-hardhat.mdc) |

---

### 🔧 DevOps e Infraestrutura

**Kubernetes, Docker, containerização, CI/CD e ferramentas de infraestrutura como código.**

📁 **2 cursor rules disponíveis**

| Nome | Arquivo |
|------|--------|
| Knative Istio Typesense Gpu | [knative-istio-typesense-gpu.mdc](devops\knative-istio-typesense-gpu.mdc) |
| Kubernetes Mkdocs Documentationpt | [kubernetes-mkdocs-documentationpt.mdc](devops\kubernetes-mkdocs-documentationpt.mdc) |

---

### 🛠️ Ferramentas e Utilitários

**Configurações para diversas ferramentas de desenvolvimento, extensões, editores e utilitários.**

📁 **15 cursor rules disponíveis**

| Nome | Arquivo |
|------|--------|
| Ascii Simulation Game | [ascii-simulation-game.mdc](ferramentas\ascii-simulation-game.mdc) |
| Convex | [convex.mdc](ferramentas\convex.mdc) |
| Cursorrules Cursor Ai Wordpress Draft Macos Prompt | [cursorrules-cursor-ai-wordpress-draft-macos-prompt.mdc](ferramentas\cursorrules-cursor-ai-wordpress-draft-macos-prompt.mdc) |
| Deno Integration Techniques | [deno-integration-techniques.mdc](ferramentas\deno-integration-techniques.mdc) |
| Github Instructions | [github-instructions.mdc](ferramentas\github-instructions.mdc) |
| Graphical Apps Development | [graphical-apps-development.mdc](ferramentas\graphical-apps-development.mdc) |
| Htmx Basic | [htmx-basic.mdc](ferramentas\htmx-basic.mdc) |
| Nativescript | [nativescript.mdc](ferramentas\nativescript.mdc) |
| Pandas Scikit Learn Guide | [pandas-scikit-learn-guide.mdc](ferramentas\pandas-scikit-learn-guide.mdc) |
| Pyqt6 Eeg Processing | [pyqt6-eeg-processing.mdc](ferramentas\pyqt6-eeg-processing.mdc) |
| Pytorch Scikit Learn | [pytorch-scikit-learn.mdc](ferramentas\pytorch-scikit-learn.mdc) |
| Tailwind Shadcn Ui Integrationpt  | [tailwind-shadcn-ui-integrationpt-.mdc](ferramentas\tailwind-shadcn-ui-integrationpt-.mdc) |
| Unity Cursor Ai C | [unity-cursor-ai-c.mdc](ferramentas\unity-cursor-ai-c.mdc) |
| Webassembly Z80 Cellular Automata | [webassembly-z80-cellular-automata.mdc](ferramentas\webassembly-z80-cellular-automata.mdc) |
| Wordpress Php Guzzle Gutenbergpt  | [wordpress-php-guzzle-gutenbergpt-.mdc](ferramentas\wordpress-php-guzzle-gutenbergpt-.mdc) |

---

### 🚀 Frameworks e Bibliotecas

**Configurações para frameworks populares como React, Next.js, Vue, Angular, Svelte, Django, FastAPI, Laravel, Rails e muitos outros.**

📁 **74 cursor rules disponíveis**

| Nome | Arquivo |
|------|--------|
| Angular Novo Elements | [angular-novo-elements.mdc](frameworks\angular-novo-elements.mdc) |
| Angular Typescript | [angular-typescript.mdc](frameworks\angular-typescript.mdc) |
| Cursor Ai React Typescript Shadcn Ui P | [cursor-ai-react-typescript-shadcn-ui-p.mdc](frameworks\cursor-ai-react-typescript-shadcn-ui-p.mdc) |
| Cursorrules Cursor Ai Nextjs 14 Tailwind Seo Setup | [cursorrules-cursor-ai-nextjs-14-tailwind-seo-setup.mdc](frameworks\cursorrules-cursor-ai-nextjs-14-tailwind-seo-setup.mdc) |
| Cursorrules File Cursor Ai Python Fastapi Api | [cursorrules-file-cursor-ai-python-fastapi-api.mdc](frameworks\cursorrules-file-cursor-ai-python-fastapi-api.mdc) |
| Htmx Django | [htmx-django.mdc](frameworks\htmx-django.mdc) |
| Htmx Flask | [htmx-flask.mdc](frameworks\htmx-flask.mdc) |
| Java Springboot Jpa | [java-springboot-jpa.mdc](frameworks\java-springboot-jpa.mdc) |
| Kotlin Springboot Best Practices | [kotlin-springboot-best-practices.mdc](frameworks\kotlin-springboot-best-practices.mdc) |
| Laravel Php 83 | [laravel-php-83.mdc](frameworks\laravel-php-83.mdc) |
| Laravel Tall Stack Best Practices | [laravel-tall-stack-best-practices.mdc](frameworks\laravel-tall-stack-best-practices.mdc) |
| Next Type Llm | [next-type-llm.mdc](frameworks\next-type-llm.mdc) |
| Nextjs App Router | [nextjs-app-router.mdc](frameworks\nextjs-app-router.mdc) |
| Nextjs Material Ui Tailwind Csspt | [nextjs-material-ui-tailwind-csspt.mdc](frameworks\nextjs-material-ui-tailwind-csspt.mdc) |
| Nextjs React Tailwind | [nextjs-react-tailwind.mdc](frameworks\nextjs-react-tailwind.mdc) |
| Nextjs React Typescript | [nextjs-react-typescript.mdc](frameworks\nextjs-react-typescript.mdc) |
| Nextjs Seo Dev | [nextjs-seo-dev.mdc](frameworks\nextjs-seo-dev.mdc) |
| Nextjs Supabase Shadcn Pwa | [nextjs-supabase-shadcn-pwa.mdc](frameworks\nextjs-supabase-shadcn-pwa.mdc) |
| Nextjs Supabase Todo App | [nextjs-supabase-todo-app.mdc](frameworks\nextjs-supabase-todo-app.mdc) |
| Nextjs Tailwind Typescript Appspt | [nextjs-tailwind-typescript-appspt.mdc](frameworks\nextjs-tailwind-typescript-appspt.mdc) |
| Nextjs Typescript App | [nextjs-typescript-app.mdc](frameworks\nextjs-typescript-app.mdc) |
| Nextjs Typescript Tailwind | [nextjs-typescript-tailwind.mdc](frameworks\nextjs-typescript-tailwind.mdc) |
| Nextjs Typescript | [nextjs-typescript.mdc](frameworks\nextjs-typescript.mdc) |
| Nextjs Vercel Supabase | [nextjs-vercel-supabase.mdc](frameworks\nextjs-vercel-supabase.mdc) |
| Nextjs Vercel Typescript | [nextjs-vercel-typescript.mdc](frameworks\nextjs-vercel-typescript.mdc) |
| Nextjs15 React19 Vercelai Tailwind | [nextjs15-react19-vercelai-tailwind.mdc](frameworks\nextjs15-react19-vercelai-tailwind.mdc) |
| Nodejs Mongodb Jwt Express Reactp | [nodejs-mongodb-jwt-express-reactp.mdc](frameworks\nodejs-mongodb-jwt-express-reactp.mdc) |
| Python 312 Fastapi Best Practices | [python-312-fastapi-best-practices.mdc](frameworks\python-312-fastapi-best-practices.mdc) |
| Python Django Best Practicespt Fi | [python-django-best-practicespt-fi.mdc](frameworks\python-django-best-practicespt-fi.mdc) |
| Python Fastapi Best Practicespt F | [python-fastapi-best-practicespt-f.mdc](frameworks\python-fastapi-best-practicespt-f.mdc) |
| Python Fastapi Scalable Api | [python-fastapi-scalable-api.mdc](frameworks\python-fastapi-scalable-api.mdc) |
| Python Fastapi | [python-fastapi.mdc](frameworks\python-fastapi.mdc) |
| Python Flask Json Guide | [python-flask-json-guide.mdc](frameworks\python-flask-json-guide.mdc) |
| Qwik Basic | [qwik-basic.mdc](frameworks\qwik-basic.mdc) |
| Qwik Tailwind | [qwik-tailwind.mdc](frameworks\qwik-tailwind.mdc) |
| React Chakra Ui | [react-chakra-ui.mdc](frameworks\react-chakra-ui.mdc) |
| React Components Creation | [react-components-creation.mdc](frameworks\react-components-creation.mdc) |
| React Graphql Apollo Client | [react-graphql-apollo-client.mdc](frameworks\react-graphql-apollo-client.mdc) |
| React Mobx | [react-mobx.mdc](frameworks\react-mobx.mdc) |
| React Native Expo Router Typescript Windows | [react-native-expo-router-typescript-windows.mdc](frameworks\react-native-expo-router-typescript-windows.mdc) |
| React Native Expo | [react-native-expo.mdc](frameworks\react-native-expo.mdc) |
| React Nextjs Ui Development | [react-nextjs-ui-development.mdc](frameworks\react-nextjs-ui-development.mdc) |
| React Query | [react-query.mdc](frameworks\react-query.mdc) |
| React Redux Typescript | [react-redux-typescript.mdc](frameworks\react-redux-typescript.mdc) |
| React Styled Components | [react-styled-components.mdc](frameworks\react-styled-components.mdc) |
| React Typescript Nextjs Nodejspt  | [react-typescript-nextjs-nodejspt-.mdc](frameworks\react-typescript-nextjs-nodejspt-.mdc) |
| React Typescript Symfony | [react-typescript-symfony.mdc](frameworks\react-typescript-symfony.mdc) |
| Solidity React Blockchain Appspt  | [solidity-react-blockchain-appspt-.mdc](frameworks\solidity-react-blockchain-appspt-.mdc) |
| Solidjs Basic | [solidjs-basic.mdc](frameworks\solidjs-basic.mdc) |
| Solidjs Tailwind | [solidjs-tailwind.mdc](frameworks\solidjs-tailwind.mdc) |
| Svelte 5 Vs Svelte 4 | [svelte-5-vs-svelte-4.mdc](frameworks\svelte-5-vs-svelte-4.mdc) |
| Sveltekit Restful Api Tailwind Css Pro | [sveltekit-restful-api-tailwind-css-pro.mdc](frameworks\sveltekit-restful-api-tailwind-css-pro.mdc) |
| Sveltekit Tailwindcss Typescriptp | [sveltekit-tailwindcss-typescriptp.mdc](frameworks\sveltekit-tailwindcss-typescriptp.mdc) |
| Sveltekit Typescript Guide | [sveltekit-typescript-guide.mdc](frameworks\sveltekit-typescript-guide.mdc) |
| Tailwind Css Nextjs Guide | [tailwind-css-nextjs-guide.mdc](frameworks\tailwind-css-nextjs-guide.mdc) |
| Tailwind React Firebase | [tailwind-react-firebase.mdc](frameworks\tailwind-react-firebase.mdc) |
| Tauri Svelte Typescript Guidept F | [tauri-svelte-typescript-guidept-f.mdc](frameworks\tauri-svelte-typescript-guidept-f.mdc) |
| Typescript Nextjs React Tailwind Supabase Cursorru | [typescript-nextjs-react-tailwind-supabase-cursorru.mdc](frameworks\typescript-nextjs-react-tailwind-supabase-cursorru.mdc) |
| Typescript Nextjs React | [typescript-nextjs-react.mdc](frameworks\typescript-nextjs-react.mdc) |
| Typescript Nextjs Supabase | [typescript-nextjs-supabase.mdc](frameworks\typescript-nextjs-supabase.mdc) |
| Typescript Nextjs | [typescript-nextjs.mdc](frameworks\typescript-nextjs.mdc) |
| Typescript Nodejs Nextjs Ai | [typescript-nodejs-nextjs-ai.mdc](frameworks\typescript-nodejs-nextjs-ai.mdc) |
| Typescript Nodejs Nextjs Apppt Fi | [typescript-nodejs-nextjs-apppt-fi.mdc](frameworks\typescript-nodejs-nextjs-apppt-fi.mdc) |
| Typescript Nodejs Nextjs React Ui Css  | [typescript-nodejs-nextjs-react-ui-css-.mdc](frameworks\typescript-nodejs-nextjs-react-ui-css-.mdc) |
| Typescript Nodejs React Vitept Fi | [typescript-nodejs-react-vitept-fi.mdc](frameworks\typescript-nodejs-react-vitept-fi.mdc) |
| Typescript React Nextjs Cloudflare Pro | [typescript-react-nextjs-cloudflare-pro.mdc](frameworks\typescript-react-nextjs-cloudflare-pro.mdc) |
| Typescript React Nextui Supabasep | [typescript-react-nextui-supabasep.mdc](frameworks\typescript-react-nextui-supabasep.mdc) |
| Typescript React | [typescript-react.mdc](frameworks\typescript-react.mdc) |
| Typescript Shadcn Ui Nextjs | [typescript-shadcn-ui-nextjs.mdc](frameworks\typescript-shadcn-ui-nextjs.mdc) |
| Typescript Vuejs | [typescript-vuejs.mdc](frameworks\typescript-vuejs.mdc) |
| Typescript Zod Tailwind Nextjspt  | [typescript-zod-tailwind-nextjspt-.mdc](frameworks\typescript-zod-tailwind-nextjspt-.mdc) |
| Vue 3 Nuxt 3 Development | [vue-3-nuxt-3-development.mdc](frameworks\vue-3-nuxt-3-development.mdc) |
| Vue 3 Nuxt 3 Typescript | [vue-3-nuxt-3-typescript.mdc](frameworks\vue-3-nuxt-3-typescript.mdc) |
| Vue3 Composition Api | [vue3-composition-api.mdc](frameworks\vue3-composition-api.mdc) |

---

### 💻 Linguagens de Programação

**Cursor rules para linguagens de programação específicas, incluindo Python, JavaScript, TypeScript, Go, Rust, Java, Kotlin, Swift e outras.**

📁 **32 cursor rules disponíveis**

| Nome | Arquivo |
|------|--------|
| Astro Typescript | [astro-typescript.mdc](linguagens\astro-typescript.mdc) |
| Chrome Extension Dev Js Typescript Pro | [chrome-extension-dev-js-typescript-pro.mdc](linguagens\chrome-extension-dev-js-typescript-pro.mdc) |
| Dragonruby Best Practices | [dragonruby-best-practices.mdc](linguagens\dragonruby-best-practices.mdc) |
| Elixir Engineer Guidelines | [elixir-engineer-guidelines.mdc](linguagens\elixir-engineer-guidelines.mdc) |
| Elixir Phoenix Docker Setup | [elixir-phoenix-docker-setup.mdc](linguagens\elixir-phoenix-docker-setup.mdc) |
| Go Backend Scalability | [go-backend-scalability.mdc](linguagens\go-backend-scalability.mdc) |
| Go Servemux Rest Api | [go-servemux-rest-api.mdc](linguagens\go-servemux-rest-api.mdc) |
| Go Temporal Dsl Prompt File | [go-temporal-dsl-prompt-file.mdc](linguagens\go-temporal-dsl-prompt-file.mdc) |
| Html Tailwind Css Javascriptpt Fi | [html-tailwind-css-javascriptpt-fi.mdc](linguagens\html-tailwind-css-javascriptpt-fi.mdc) |
| Htmx Go Basic | [htmx-go-basic.mdc](linguagens\htmx-go-basic.mdc) |
| Htmx Go Fiber | [htmx-go-fiber.mdc](linguagens\htmx-go-fiber.mdc) |
| Javascript Astro Tailwind Csspt F | [javascript-astro-tailwind-csspt-f.mdc](linguagens\javascript-astro-tailwind-csspt-f.mdc) |
| Javascript Chrome Apis | [javascript-chrome-apis.mdc](linguagens\javascript-chrome-apis.mdc) |
| Javascript Typescript Code Quality Pro | [javascript-typescript-code-quality-pro.mdc](linguagens\javascript-typescript-code-quality-pro.mdc) |
| Linux Nvidia Cuda Python | [linux-nvidia-cuda-python.mdc](linguagens\linux-nvidia-cuda-python.mdc) |
| Python  Typescript Guide | [python--typescript-guide.mdc](linguagens\python--typescript-guide.mdc) |
| Python Best Practices | [python-best-practices.mdc](linguagens\python-best-practices.mdc) |
| Python Containerization | [python-containerization.mdc](linguagens\python-containerization.mdc) |
| Python Developer | [python-developer.mdc](linguagens\python-developer.mdc) |
| Python Github Setup | [python-github-setup.mdc](linguagens\python-github-setup.mdc) |
| Python Llm Ml Workflow | [python-llm-ml-workflow.mdc](linguagens\python-llm-ml-workflow.mdc) |
| Python Projects Guide | [python-projects-guide.mdc](linguagens\python-projects-guide.mdc) |
| Scala Kafka | [scala-kafka.mdc](linguagens\scala-kafka.mdc) |
| Solidjs Typescript | [solidjs-typescript.mdc](linguagens\solidjs-typescript.mdc) |
| Swiftui Guidelines | [swiftui-guidelines.mdc](linguagens\swiftui-guidelines.mdc) |
| Typescript Axios | [typescript-axios.mdc](linguagens\typescript-axios.mdc) |
| Typescript Clasp | [typescript-clasp.mdc](linguagens\typescript-clasp.mdc) |
| Typescript Code Convention | [typescript-code-convention.mdc](linguagens\typescript-code-convention.mdc) |
| Typescript Expo Jest Detox | [typescript-expo-jest-detox.mdc](linguagens\typescript-expo-jest-detox.mdc) |
| Typescript Llm Tech Stack | [typescript-llm-tech-stack.mdc](linguagens\typescript-llm-tech-stack.mdc) |
| Typescript Nestjs Best Practicesp | [typescript-nestjs-best-practicesp.mdc](linguagens\typescript-nestjs-best-practicesp.mdc) |
| Typescript Vite Tailwind | [typescript-vite-tailwind.mdc](linguagens\typescript-vite-tailwind.mdc) |

---

### 📱 Desenvolvimento Mobile

**Regras específicas para desenvolvimento de aplicativos móveis com Flutter, React Native, Swift/SwiftUI e Android.**

📁 **3 cursor rules disponíveis**

| Nome | Arquivo |
|------|--------|
| Android Jetpack Compose | [android-jetpack-compose.mdc](mobile\android-jetpack-compose.mdc) |
| Flutter App Expert | [flutter-app-expert.mdc](mobile\flutter-app-expert.mdc) |
| Flutter Riverpod | [flutter-riverpod.mdc](mobile\flutter-riverpod.mdc) |


---

## 🤝 Contribuindo

Encontrou um problema ou quer sugerir melhorias?

1. Abra uma issue descrevendo o problema ou sugestão
2. Faça um fork do repositório
3. Crie um branch para sua feature (`git checkout -b feature/MinhaFeature`)
4. Commit suas mudanças (`git commit -m 'Adiciona nova feature'`)
5. Push para o branch (`git push origin feature/MinhaFeature`)
6. Abra um Pull Request

## 📝 Estrutura do Projeto

```
cursorrules-organized/
├── backend/              # APIs e serviços backend
├── best-practices/       # Melhores práticas gerais
├── blockchain/           # Desenvolvimento blockchain
├── data-science/         # Data science e ML
├── devops/              # DevOps e infraestrutura
├── ferramentas/         # Ferramentas e utilitários
├── frameworks/          # Frameworks web
├── linguagens/          # Linguagens de programação
├── mobile/              # Desenvolvimento mobile
├── testing/             # Testing e QA
└── step-by-step/        # Documentação do processo
```

## 🔧 Scripts Utilitários

Este repositório inclui scripts para facilitar o uso dos cursor rules:

- `organizar_cursorrules.py` - Organiza os cursor rules baixados em categorias
- `gerar_readme.py` - Gera automaticamente este README.md
- `aplicar_cursorrule.py` - Aplica cursor rules em seus projetos

## 📖 Documentação

Para documentação detalhada sobre o processo de organização e uso, consulte a pasta [`step-by-step/`](step-by-step/).

## 🙏 Créditos

- **Fonte Original**: [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules)
- **Organização e Curadoria**: Este repositório
- **Comunidade**: Todos os contribuidores dos cursor rules originais

## 📄 Licença

Este projeto é distribuído sob a licença CC0-1.0 (Creative Commons Zero), assim como o projeto original.

Você pode copiar, modificar, distribuir e executar o trabalho, mesmo para fins comerciais, tudo sem pedir permissão.

---

⭐ Se este repositório foi útil para você, considere dar uma estrela!

**Última atualização**: 22 de outubro de 2025

