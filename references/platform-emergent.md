# Platform Reference — Emergent

**Última verificação:** 2026-12-26, documentação oficial do Emergent.

Emergent oferece agentes principais selecionáveis, sub-agentes com contexto filtrado, preview, testes, GitHub, deployment, rollback/forking, MCP, custom agents e um Mobile Agent baseado em Expo. Disponibilidade, nomes, planos, custos e limites mudam; revalide antes de decidir.

Fontes oficiais principais:

- https://emergent.sh/docs/talk-it-through
- https://emergent.sh/docs/when-something-breaks
- https://help.emergent.sh/understanding-models-e1-e2-e3-maxx
- https://emergent.sh/glossary/e-3-agent
- https://emergent.sh/glossary/maxx-mode
- https://help.emergent.sh/first-app
- https://help.emergent.sh/context-limits
- https://help.emergent.sh/github-integration
- https://help.emergent.sh/prompting-basics
- https://help.emergent.sh/mcp-model-context-protocol
- https://help.emergent.sh/mobile-app-development
- https://help.emergent.sh/pre-deployment-health-check

## Escolha do agente

Agente e modelo de linguagem são escolhas separadas. A documentação atual apresenta E1, E2, E3 e Mobile. **O agente é escolhido antes da primeira mensagem e vale para todo o job**; mudar exige outro job ou fork. Não codifique uma tabela eterna. Na data do uso:

1. confirme opções disponíveis na conta/projeto;
2. escolha pelo tipo de trabalho e risco;
3. use o agente mais simples que consiga sustentar o contrato;
4. registre por que foi escolhido;
5. para trocar, salve no GitHub, registre o estado e abra um novo job ou fork.

Heurística:

- **E1:** padrão. Constrói passo a passo, com a pessoa conduzindo;
- **E2:** quando o risco está nas integrações e é preciso provar que elas funcionam juntas;
- **E3:** autônomo. Planeja em fases e comanda o E1 como sub-agente. Exige o contrato de
  autonomia completo, porque a pessoa intervém menos;
- **Mobile:** projeto Expo/React Native;
- **custom/pro mode:** fluxo especializado com contrato explícito.

**Plan mode:** use no E1 e no E2 para obter proposta antes de construir. Ele não existe em
sessões E3 e Brainstorm; nelas, peça o plano no próprio prompt e proíba a implementação até
a aprovação.

**Maxx mode:** planeja e valida mais, e consome bem mais créditos, sem multiplicador
publicado. É do plano Pro. Defina um teto antes de ligar e reserve para o trecho complexo.

Nomes como E1.5 e Prototype aparecem em material antigo. Esses nomes são claims voláteis, não
identidade permanente da skill.

## Contrato de autonomia

Antes de iniciar, declare:

- objetivo e fora de escopo;
- decisões que o agente pode tomar;
- ações que exigem aprovação;
- dados e credenciais permitidos;
- orçamento ou limite operacional;
- sensores obrigatórios;
- checkpoint/savepoint;
- stop conditions;
- escalation conditions;
- rollback.

Exemplo de stop condition:

> Pare quando duas iterações consecutivas não produzirem nova evidência diagnóstica, repetirem a mesma falha, exigirem ampliar escopo/credencial/custo ou contradisserem o contrato.

Isso substitui regras cegas como “duas tentativas” ou “quatro prompts”.

## Contexto, sub-agentes e forking

Sub-agentes recebem contexto filtrado; o agente principal continua responsável por coerência. Em projetos longos:

- mantenha brief, decisões e estado em arquivos/GitHub;
- salve em marcos verificáveis;
- faça fork quando exploração precisa divergir sem contaminar a linha estável;
- compare alternativas por critérios, não por entusiasmo do agente;
- reancore quando o contexto perder fatos, escopo ou decisões.

## Stack e arquitetura

Não presuma uma única stack para todos os modos. O Mobile Agent documenta stack fixa Expo/React Native + FastAPI + MongoDB; outros agentes e integrações podem produzir arquiteturas diferentes.

Em projeto existente, inspecione. Em greenfield, escolha a menor arquitetura que entrega valor. Defina banco, auth, APIs, filas, storage e observabilidade somente quando o comportamento exigir.

## GitHub e savepoints

GitHub é a fonte durável para trabalho relevante:

1. branch isolada;
2. checkpoint antes de mudança arriscada;
3. commits pequenos;
4. testes antes de merge;
5. PR para revisão;
6. rollback praticável.

Não deixe uma longa conversa ser a única memória do projeto.

## Integrações, MCP e Universal Key

MCP e integrações ampliam o alcance do agente. Para cada ferramenta, registre:

- servidor/provedor e owner;
- operações read/write;
- dados e escopos;
- secrets;
- limites de custo;
- confirmação humana;
- idempotência e rollback;
- logs/auditoria.

Nunca cole secret em texto de exemplo ou prompt. Use mecanismo seguro da plataforma e ambiente de teste.

## Mobile Agent

Quando o modo for Mobile:

- declare Expo/React Native desde o início;
- modele telas, navegação, safe areas, permissões e offline;
- conheça a stack fixa documentada;
- teste preview sem confundi-lo com build nativo;
- exporte/salve no GitHub;
- use EAS/dev builds e aparelhos para recursos nativos;
- TestFlight/Play internal testing antes da produção;
- OTA somente dentro dos limites do runtime;
- store submission separada e aprovada.

## Prompt inicial

```text
Antes de construir, confirme o agente atual e produza um plano.

Objetivo: [resultado]
Modo: [prototype/web/mobile/custom]
Estado: [novo/existente]
Escopo e fora de escopo: [itens]
Autonomia permitida: [decisões]
Aprovação exigida: [ações]
Stop/escalation conditions: [regras]
Verificação: [sensores]
Git checkpoint: [branch/savepoint]

Não implemente até apresentar fatos observados, riscos, plano e custo/impacto provável.
```

## Prompt de fase

```text
Execute somente [slice] do plano aprovado.

Preserve: [itens]
Arquivos/recursos permitidos: [lista]
Contrato: [comportamento]
Dados: [sintéticos/ambiente]
Sensores: [testes]
Stop conditions: [regras]

Não publique nem use credenciais/produção.
Ao terminar, mostre diff, evidência nova, resultado e próximo checkpoint.
```

## Verificação independente

O health check e os testes do agente são sensores, não prova absoluta. Para risco material:

- use uma segunda sessão/agente ou revisão humana;
- verifique requisitos e diff sem confiar no resumo do autor;
- rode testes determinísticos;
- teste auth, dados, pagamentos e integrações negativamente;
- valide fluxo real e rollback.

## Claims voláteis

Não grave preços, créditos, contexto, tiers, modelos ou prazos de suporte. Consulte documentação oficial no momento da decisão e identifique a data.
