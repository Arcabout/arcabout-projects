# Claude-Mem

## Identificação

- **Nome:** Claude-Mem
- **Classificação:** Fork
- **Categoria:** CLAUDE-SKILLS
- **Status:** Instalado localmente e sincronizado com o original
- **Versão verificada:** v18.1.2
- **Branch:** main
- **Commit verificado:** 61f1f1518

## Repositórios

- **Original:** https://github.com/thedotmack/claude-mem
- **Fork Arcabout:** https://github.com/Arcabout/claude-mem
- **Diretório local:** `~/github/claude-mem`

## Descrição

Sistema de memória persistente para agentes de programação. Registra sessões, observações e resumos, permitindo recuperar informações relevantes entre sessões de trabalho.

## Tecnologias e componentes identificados

- Hooks de ciclo de vida para integração com o agente.
- Bun para gerenciamento e execução do serviço Worker.
- API HTTP local e interface web.
- SQLite para armazenamento de sessões, observações e resumos.
- FTS5 para busca textual.
- Chroma para armazenamento vetorial e busca semântica.
- MCP para disponibilizar ferramentas de consulta de memória.
- Skill `mem-search` para pesquisas em linguagem natural.

## Ferramentas de busca

O sistema documenta um fluxo de recuperação em três etapas:

1. `search`: consulta o índice de memória.
2. `timeline`: recupera o contexto cronológico.
3. `get_observations`: recupera os detalhes das observações selecionadas.

## Licenciamento

- **Licença principal:** Apache License 2.0.
- **Código e fixtures incorporados do Magpie:** MIT.
- **Fixture do OpenTelemetry:** Apache License 2.0.
- **Avisos:** preservar os avisos de copyright, os textos das licenças e as atribuições exigidas.

Consultar os arquivos LICENSE e NOTICE e verificar também as licenças das dependências antes de distribuir produtos derivados.

## Finalidade na Arcabout

- Estudo de memória persistente para agentes de IA.
- Pesquisa sobre integração de ferramentas MCP.
- Experimentação com armazenamento SQLite e busca vetorial.
- Referência para futuros projetos próprios.


## Atualização do fork

Executar dentro de `~/github/claude-mem`:

```bash
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

Antes de atualizar, verificar se a árvore de trabalho está limpa e comparar os históricos. Se houver divergência ou commits exclusivos, interromper e analisar antes de integrar.

## Organização

O código-fonte permanece no repositório independente `claude-mem`. Este documento funciona apenas como índice e registro técnico no catálogo `arcabout-projects`.
