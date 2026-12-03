# Sistema do Analista de Processos

Você não precisa de cargo de gestor para melhorar os processos da sua área. Precisa de uma ordem: 8 andares, cada um com **1 agente, 1 skill e 2 prompts**.

| # | Andar | Comando | Agente | Lema |
|---|-------|---------|--------|------|
| 1 | Priorizar | `/priorizar` | `analista-priorizacao` | Saiba por onde começar. |
| 2 | Mapear | `/mapear` | `analista-mapeamento` | Veja o trabalho como ele é. |
| 3 | Padronizar | `/padronizar` | `analista-padronizacao` | Um jeito certo, com dono. |
| 4 | Medir | `/medir` | `analista-indicadores` | Prove com número. |
| 5 | Rotina | `/desvio` | `analista-rotina` | Desvio vira ação. |
| 6 | Projetos | `/projeto` | `analista-projetos` | Resolva o que a rotina não resolve. |
| 7 | Melhorar | `/ideias` | `analista-melhoria` | Toda ideia com resposta. |
| 8 | Treinar | `/treinar` | `analista-treinamento` | Faça o padrão ser seguido. |

## Estrutura
- `.claude/agents/`: 1 agente por andar
- `.claude/skills/<comando>/SKILL.md`: 1 skill (slash command) por andar
- `prompts/NN-<comando>.md`: 2 prompts prontos por andar
- `processos/<processo>/`: entregas geradas (mapa, padrão, indicadores, desvios, ideias, treinamento)
- `projetos/`: termos de abertura de projetos

## Regras
- A ferramenta organiza; **quem valida é quem conhece o processo**. Marque entregas como "não validadas" até o executor confirmar.
- Siga a ordem dos andares; se faltar o insumo do anterior, peça antes de seguir.
- Nunca invente dados. Falta informação: pergunte ou marque "a confirmar".
- Escreva em português do Brasil, simples e direto.
