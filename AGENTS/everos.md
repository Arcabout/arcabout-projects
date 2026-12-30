# EverOS

## Identificação

- **Nome:** EverOS
- **Classificação:** Fork
- **Categoria:** AGENTS
- **Status:** Instalado localmente e sincronizado com o original
- **Branch:** main
- **Commit verificado:** 1b239e7a

## Repositórios

- **Original:** https://github.com/EverMind-AI/EverOS
- **Fork Arcabout:** https://github.com/Arcabout/EverOS
- **Diretório local:** `~/github/EverOS`

## Descrição

Plataforma de memória compartilhada e persistente para agentes de IA, baseada em arquivos Markdown locais, com suporte a múltiplos agentes e opções de execução local ou em nuvem.

## Licenciamento

- **Licença principal:** Apache License 2.0.
- **Copyright:** 2025 EverMind AI.
- **Uso comercial:** Permitido para o código principal, respeitando as condições da Apache-2.0.
- **NOTICE:** Preservar os avisos e atribuições nas redistribuições.
- **Restrição importante:** `tests/fixtures/long_conversation_locomo_caroline_melanie.json` possui licença CC BY-NC 4.0 e não pode ser usado comercialmente.
- **Dependência opcional:** CairoSVG sob LGPL-3.0, incluída pela opção multimodal.

Verificar separadamente as licenças de dependências, modelos, dados e serviços externos antes de distribuir produtos derivados.

## Finalidade na Arcabout

- Estudo de memória persistente e compartilhada para agentes de IA.
- Experimentação e referência para projetos próprios.

## Atualização do fork

Executar dentro de `~/github/EverOS`:

```bash
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

Antes de atualizar, verificar se a árvore de trabalho está limpa e comparar os históricos. Se houver divergência ou commits exclusivos, interromper e analisar antes de integrar.

## Organização

O código-fonte permanece no repositório independente `EverOS`. Este documento funciona apenas como índice e registro no catálogo `arcabout-projects`.
