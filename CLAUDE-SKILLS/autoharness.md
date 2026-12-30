# AutoHarness

## Identificação

- **Nome:** AutoHarness
- **Classificação:** Fork
- **Categoria:** CLAUDE-SKILLS
- **Status:** Instalado localmente e sincronizado com o original
- **Branch:** main
- **Commit verificado:** 8165c7b

## Repositórios

- **Original:** https://github.com/tigerless-labs/autoharness
- **Fork Arcabout:** https://github.com/Arcabout/autoharness
- **Diretório local:** `~/github/autoharness`

## Descrição

Camada de autoaprendizagem para agentes de IA, atualmente integrada ao Claude Code. Aprende Skills a partir de sessões reais de trabalho, agrupa Skills semelhantes, atualiza conhecimentos existentes e identifica Skills que deixaram de ser utilizadas. Mantém registros das decisões e alterações realizadas.

## Licenciamento

- **Licença:** MIT.
- **Copyright:** 2026 ryan.
- **Uso comercial:** Permitido, respeitando as condições da MIT.
- **Condição:** Preservar o aviso de copyright e o texto da licença em cópias ou partes substanciais do software.

Verificar separadamente as licenças de dependências, modelos, dados e serviços externos antes de distribuir produtos derivados.

## Finalidade na Arcabout

- Estudo e referência para Skills autoevolutivas.
- Experimentação com aprendizagem a partir de sessões reais de agentes.
- Pesquisa de mecanismos de organização, atualização e validação de Skills.

## Atualização do fork

Executar dentro de `~/github/autoharness`:

```bash
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

Antes de atualizar, verificar se a árvore de trabalho está limpa e comparar os históricos. Se houver divergência ou commits exclusivos, interromper e analisar antes de integrar.

## Organização

O código-fonte permanece no repositório independente `autoharness`. Este documento funciona apenas como índice e registro no catálogo `arcabout-projects`.
