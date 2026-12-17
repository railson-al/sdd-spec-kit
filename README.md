# SDD: modelo de Spec-Driven Development

Um prompt não é um sistema. Este repositório é o modelo que eu uso para construir software com agentes de IA: antes de pedir código, eu escrevo o que precisa ser feito, decido como fazer, quebro em tarefas e só então implemento e reviso.

Aqui você encontra os arquivos em branco para começar o seu projeto e um exemplo completo preenchido, de um sistema de pedidos para um vendedor que perde pedidos no meio das conversas do WhatsApp.

## O que é SDD

Spec-Driven Development (desenvolvimento guiado por especificação) é um jeito de trabalhar em que a especificação vem antes do código e manda nele.

- **A spec é a fonte da verdade.** Ela descreve o problema, quem usa, o que o sistema precisa fazer e como medir se deu certo. Nada de tecnologia nela.
- **O código responde à spec.** Cada requisito vira tarefa, cada tarefa vira código e teste, e a revisão compara o resultado com a spec.
- **Mudou o comportamento? Muda a spec primeiro.** Assim a documentação nunca fica para trás.

Com agentes de IA isso faz ainda mais diferença. Um prompt solto gera código que parece certo, mas resolve o problema que o agente imaginou. Uma spec dá ao agente o contexto completo, e você revisa cada etapa antes de seguir.

## As cinco etapas

![As cinco etapas do SDD e o arquivo que cada uma gera](./assets/fluxo-sdd.svg)

| Etapa | O que você faz | Arquivo do exemplo |
|-------|----------------|--------------------|
| 1. Especificar | Descreve o problema, as histórias do usuário (P1, P2...), os requisitos (FR-001...) e os critérios de sucesso (SC-001...). | `specs/001-orders/spec.md` |
| 2. Planejar | Escolhe a stack, desenha o modelo de dados e as rotas, e confere se o plano respeita as regras do projeto. | `specs/001-orders/plan.md` |
| 3. Tarefas | Quebra o plano em tarefas pequenas, agrupadas por história, com os testes antes do código. | `specs/001-orders/tasks.md` |
| 4. Implementar | Executa as tarefas uma fase por vez e valida cada checkpoint. | o código do seu projeto |
| 5. Revisar | Compara o que foi entregue com a spec, não com o gosto pessoal. | `specs/001-orders/checklists/requirements.md` |

As regras que valem para o projeto inteiro ficam na constitution, em `.specify/memory/constitution.md`. Você escreve uma vez e todas as features seguem.

## Como os arquivos se ligam

![Como constitution, spec, plan e tasks se ligam](./assets/artefatos-sdd.svg)

Cada arquivo nasce do anterior e aponta para ele. O plano só segue se respeitar a constitution, toda tarefa pertence a uma história da spec e todo requisito é coberto por pelo menos uma tarefa (veja a tabela "Requirement Coverage" no `tasks.md` do exemplo).

## Implementar e revisar

![Ciclo de implementar e revisar contra a spec](./assets/ciclo-revisao.svg)

Cada fase do `tasks.md` segue o mesmo ciclo: testes primeiro, código até os testes passarem e revisão contra a spec. Se algo não bate, a spec muda antes do código.

## O que tem neste repositório

```text
templates/                   # em branco: é por aqui que você começa
├── constitution-template.md
├── spec-template.md
├── plan-template.md
├── tasks-template.md
└── checklist-template.md
.specify/
└── memory/
    └── constitution.md      # regras do projeto (exemplo preenchido)
specs/                       # exemplo preenchido, para consulta
└── 001-orders/
    ├── spec.md              # o quê e por quê
    ├── plan.md              # como (stack, dados, rotas)
    ├── tasks.md             # lista de tarefas
    └── checklists/
        └── requirements.md  # checklist de revisão
assets/                      # diagramas deste README
```

Os arquivos estão em inglês, que é o formato mais comum para specs e funciona com qualquer agente.

## Como usar com um agente de IA

Funciona com Claude Code, Cursor, Copilot ou qualquer agente que leia os arquivos do projeto.

1. Copie a pasta `templates/` para o seu projeto. O exemplo dos pedidos em `specs/` serve só para consulta.
2. Escreva as regras do projeto a partir de `templates/constitution-template.md` e salve em `.specify/memory/constitution.md`.
3. Crie a pasta da sua feature, por exemplo `specs/001-minha-feature/`, e peça ao agente: "Use `templates/spec-template.md` como formato e `specs/001-orders/spec.md` como exemplo, e escreva em `specs/001-minha-feature/spec.md` a spec desta feature: [descreva o problema]. Não escreva código. Marque com [NEEDS CLARIFICATION] tudo o que eu não disse."
4. Responda as dúvidas até não sobrar nenhum `[NEEDS CLARIFICATION]` e revise a spec.
5. Peça o `plan.md` a partir de `templates/plan-template.md` e revise. Depois peça o `tasks.md` a partir de `templates/tasks-template.md` e revise.
6. Na implementação, peça uma fase do `tasks.md` por vez e rode os testes no fim de cada uma.
7. No fim, peça ao agente para conferir o código contra a spec usando o checklist de revisão.

## Dicas

- A spec fala do problema, não da solução. Se aparecer nome de framework no `spec.md`, ele está no lugar errado.
- Django e React aparecem no `plan.md` do exemplo só como referência. Troque pela stack que você usa: a spec continua a mesma.
- A primeira história (P1) sozinha já deve ser um produto usável. Entregue ela antes de começar a próxima.

## Referência e licença

Os templates deste repositório são baseados no [Spec Kit](https://github.com/github/spec-kit), do GitHub, distribuído sob a licença MIT. O texto da licença original está em [`LICENSE-spec-kit.txt`](./LICENSE-spec-kit.txt).
