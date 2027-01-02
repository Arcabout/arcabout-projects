# Vercel Skills

- **Projeto original:** https://github.com/vercel-labs/skills
- **Fork Arcabout:** https://github.com/Arcabout/vercel-skills
- **Documentação e catálogo:** https://skills.sh/vercel-labs/skills
- **Categoria:** AGENTS
- **Tipo:** ferramenta CLI para descoberta, instalação, gerenciamento e atualização de Agent Skills
- **Linguagem principal:** TypeScript
- **Runtime:** Node.js >= 22.20
- **Licença:** MIT — Vercel, Inc. (2026)
- **Avisos adicionais:** ThirdPartyNoticeText.txt registra dependências MIT e ISC; preservar os avisos originais.
- **Sincronização verificada:** main, sem divergências em relação a upstream/main (0/0).

## Descrição

CLI do ecossistema Open Agent Skills. Permite localizar, instalar, atualizar, sincronizar e organizar Skills provenientes de repositórios Git, URLs e caminhos locais.

## Recursos principais

- Descoberta e pesquisa de Skills.
- Instalação e atualização de Skills.
- Sincronização por meio de skills-lock.json.
- Inicialização e criação de novas Skills.
- Integração com Claude Code, Codex, OpenCode, Cursor e outros agentes (78 agentes segundo o README consultado).
- Documentação de CLI, agentes suportados, criação de Skills e API.

## Observações técnicas

- É uma ferramenta de gerenciamento e distribuição de Skills, não apenas uma coleção de Skills.
- Não é obrigatório para utilizar individualmente as Skills de outros repositórios.
- O projeto utiliza telemetria; o README documenta opções de desativação por variáveis de ambiente.
- A licença MIT permite uso comercial, respeitando os avisos e licenças de terceiros.

## Estrutura principal

Diretórios relevantes: bin, cli-preview, docs, schema, scripts, skills, src e tests.

## Uso futuro

Referência para estudar interoperabilidade entre agentes, distribuição de Skills, gerenciamento de dependências e sincronização de configurações.
