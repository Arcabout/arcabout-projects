# Vercel Agent Skills

## Identificação
- **Projeto original:** https://github.com/vercel-labs/agent-skills
- **Fork:** https://github.com/Arcabout/Vercel-agent-skills
- **Catálogo skills.sh:** https://skills.sh/vercel-labs/agent-skills
- **Categoria:** AGENTS
- **Tipo:** Coleção de Agent Skills para agentes de desenvolvimento com IA.

## Descrição
Coleção de instruções e recursos que ampliam as capacidades de agentes de programação em projetos Vercel, React, React Native e desenvolvimento web.

## Skills identificadas
1. `composition-patterns` — padrões de composição React.
2. `deploy-to-vercel` — implantação de aplicações na Vercel.
3. `react-best-practices` — boas práticas de React e Next.js.
4. `react-native-skills` — orientações para React Native e Expo.
5. `react-view-transitions` — transições de visualização em aplicações React.
6. `vercel-cli-with-tokens` — uso da CLI da Vercel com tokens.
7. `vercel-optimize` — análise de desempenho, custos e confiabilidade.
8. `web-design-guidelines` — auditoria de interfaces, acessibilidade e experiência do usuário.
9. `writing-guidelines` — revisão de documentação e textos.

## Estrutura e tecnologia
- Formato baseado no padrão Agent Skills, com diretório individual e arquivo obrigatório `SKILL.md`.
- Estrutura principal: `skills/`, `packages/`, `scripts/`, `AGENTS.md`, `CLAUDE.md` e `skills.sh.json`.
- Pacote: `@vercel-labs/agent-skills`.
- Configuração: ESM (`type: module`), `private: true`.
- Dependência declarada: `yaml` versão `2.9.0`.
- Scripts opcionais em Bash e Node.js (`.mjs`).
- Carregamento sob demanda e divulgação progressiva de referências.

## Instalação documentada
Instalar uma Skill específica:
```bash
npx skills add vercel-labs/agent-skills --skill NOME-DA-SKILL
```
Instalação geral documentada no README:
```bash
npx skills add vercel-labs/agent-skills
```

## Licença e uso comercial
**Licença não identificada:** não foi encontrado arquivo `LICENSE`, `COPYING` ou `NOTICE` no repositório durante a análise.
`private: true` no package.json não constitui uma licença.
Não presumir autorização para redistribuição ou uso comercial. É necessário esclarecer os direitos com os responsáveis pelo projeto antes dessas utilizações.

## Sincronização do fork
- Branch: `main`.
- Commit verificado: `18e8440`.
- Comparação com `upstream/main`: `0 0` — sincronizado na última conferência.
- Diretório local: `~/github/vercel-agent-skills`.

## Observações
- Foram encontrados 9 arquivos `SKILL.md` na estrutura atual.
- A lista do README e os metadados de agrupamento não refletem integralmente os nove diretórios encontrados.
- Projeto de referência para estudo de arquitetura, organização e distribuição de Agent Skills.
