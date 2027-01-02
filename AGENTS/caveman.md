# Caveman

- **Projeto original:** https://github.com/JuliusBrussee/caveman
- **Fork:** https://github.com/Arcabout/caveman
- **Categoria:** AGENTS
- **Versão analisada:** 5.1.0
- **Autor:** Julius Brussee
- **Licença principal:** Apache-2.0, com licença MIT adicional para código abrangido por `LICENSE-MIT`.

## Visão geral

Caveman é uma ferramenta de otimização para agentes de programação com IA. Seu objetivo é reduzir o volume de tokens produzidos, lidos e processados pelos agentes, preservando a precisão do código e das tarefas.

## Funcionalidades principais

- **Say less:** reduz a extensão das respostas dos agentes sem modificar os prompts do usuário.
- **Read less:** comprime logs, código, diffs, JSON, CSV, documentação e saídas de testes antes da leitura pelo modelo.
- **Auto:** seleciona modelo e nível de esforço para cada solicitação.
- **Blocks:** permite reutilizar scripts escritos pelo agente.
- **Waste fixes:** identifica e reduz desperdício de tokens.
- **Browse:** retorna conteúdo de páginas web em formato comprimido.
- **Cavecrew:** disponibiliza presets de subagentes investigator, builder e reviewer.

## Integrações

Compatível com mais de 30 agentes e ferramentas, incluindo Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Windsurf, GitHub Copilot, Cline, Continue, Roo Code, OpenHands, Qwen Code e outros.

A instalação unificada detecta os agentes disponíveis e utiliza os mecanismos nativos de instalação de cada ferramenta. Algumas integrações oferecem hooks, plugins, extensões, regras ou skills.

## Arquitetura e tecnologias

- **Go:** motor principal, módulos de processamento, navegação e integração com ferramentas.
- **Node.js / JavaScript:** instalador, CLI, hooks e integrações.
- **TypeScript:** SDKs, middleware, contratos compartilhados e pacotes auxiliares.
- **Python:** SDK, middleware e ferramentas de benchmark.
- **Gerenciador de pacotes:** pnpm 10.14.0.
- **Banco de dados:** dependências para SQLite e PostgreSQL; a presença das dependências não significa que ambos sejam obrigatórios em todas as instalações.
- **Outras tecnologias:** Chromium/CDP, QuickJS, Tree-sitter e tokenizer.

## Estrutura identificada

- `engine/`: motor e processamento.
- `browse/`: integração de navegação.
- `agents/`: definições e ferramentas auxiliares de agentes.
- `commands/`: comandos e modos de operação.
- `installer/`: instalação e detecção de agentes.
- `packages/`: CLI, SDKs, middleware e pacotes compartilhados.
- `skills/`: skills disponibilizadas pelo projeto.
- `mcp/` e `src/mcp-servers/`: componentes relacionados a MCP.
- `extension/` e diretórios de plugins: integrações adicionais.
- `benchmarks/`: ferramentas e dados de avaliação.

## Benchmarks informados pelo projeto

- O README apresenta resultados de redução de custo e tokens em sessões de programação, incluindo um benchmark de 32 tarefas com Sonnet 5.5.
- Também apresenta comparações com Codex e Claude Code no Terminal-Bench 4.
- Os resultados são medições divulgadas pelos próprios autores e dependem dos modelos, configurações, tarefas e preços utilizados.
- Algumas comparações são identificadas como intermediárias ou ainda inconclusivas. Não devem ser interpretadas como garantia de desempenho.

## Requisitos e observações

- O instalador principal declara requisito de Node.js 18 ou superior.
- A CLI de compressão e roteamento e a configuração inicial exigem Node.js 22.13 ou superior.
- O projeto oferece instruções específicas para macOS, Linux, Windows e WSL.
- O repositório contém componentes e dependências de terceiros com licenças próprias.

## Licenciamento

A licença principal é Apache-2.0. O repositório também contém `LICENSE-MIT`, `NOTICE`, `LICENSING.md` e avisos específicos em alguns componentes. Antes de redistribuir ou incorporar partes do projeto, verificar o escopo de cada licença e preservar os avisos aplicáveis. A licença principal não substitui as obrigações das dependências de terceiros.

## Situação do fork

- Fork criado na conta Arcabout.
- Repositório local: `~/github/caveman`.
- Branch principal: `main`.
- Sincronização com upstream verificada: `0 0`.
- Working tree verificado como limpo antes da catalogação.
- Finalidade: referência, estudo e avaliação futura.

## Referências

- Original: https://github.com/JuliusBrussee/caveman
- Fork: https://github.com/Arcabout/caveman
- Instalação e compatibilidade: https://github.com/JuliusBrussee/caveman/blob/main/INSTALL.md
- Licenciamento: https://github.com/JuliusBrussee/caveman/blob/main/LICENSING.md
