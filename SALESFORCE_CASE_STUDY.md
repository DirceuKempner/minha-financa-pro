# Salesforce Case Study — Minha Finança Pro

## Contexto

O Minha Finança Pro nasceu de uma necessidade operacional: transformar o acompanhamento financeiro de clientes em um processo organizado, rastreável e orientado por dados.

O projeto começou como um controle financeiro e evoluiu a partir de requisitos reais de negócio até uma estrutura de consultoria multiusuário.

## 1. Discovery e levantamento de requisitos

### Problemas identificados

- Dados financeiros dispersos.
- Falta de visão única do cliente.
- Dificuldade de acompanhar ações combinadas.
- Falta de separação entre acesso do consultor e acesso do cliente.
- Necessidade de histórico.
- Risco de decisões com dados incompletos.

### Requisitos derivados

- Cadastro de clientes.
- Workspaces separados.
- Perfis e permissões.
- Reuniões e tarefas.
- Indicadores e relatórios.
- Portal do cliente.
- Histórico de acompanhamento.
- Dados confirmados versus não verificados.
- Controle de qualidade/frescor da informação.

## 2. Mapeamento de processo

Fluxo principal:

1. Cliente é cadastrado.
2. Levantamento inicial é realizado.
3. Cliente recebe acesso individual.
4. Dados financeiros são registrados.
5. Sistema calcula sinais e identifica inconsistências.
6. Consultor revisa contexto e prioridades.
7. Reunião é registrada.
8. Ações são atribuídas.
9. Cliente executa e atualiza informações.
10. Consultor mede evolução no ciclo seguinte.

## 3. Modelagem equivalente em Salesforce

Uma possível implementação Salesforce do mesmo processo poderia utilizar:

### Objetos

- `Client__c`
- `Financial_Assessment__c`
- `Consultation__c`
- `Action_Item__c`
- `Financial_Goal__c`
- `Consent__c`

### Segurança

- Profiles / Permission Sets
- Sharing Rules
- Record ownership
- Experience Cloud para cliente

### Automação

- Flow para onboarding
- Flow para tarefas vencidas
- Flow para atualização de status
- Scheduled Flow para follow-up
- Validation Rules para qualidade de dados

### Analytics

- Reports
- Dashboards
- KPIs por carteira
- Clientes que precisam de atenção
- Ações atrasadas
- Onboarding / diagnóstico incompleto

## 4. Data quality

Uma das principais decisões do projeto foi não tratar ausência de registro como ausência de patrimônio ou obrigação.

Exemplo:

`Dívida cadastrada = 0`

não significa automaticamente:

`Cliente confirmou que não possui dívidas`.

Por isso o processo passou a diferenciar:

- Ainda não verificado
- Confirmado que não possui
- Possui — cadastro deve existir

Esse tipo de regra seria um forte candidato a **Validation Rules, Flow e campos de status** em Salesforce.

## 5. Segurança e experiência

O projeto passou de um painel único para um modelo em que:

- Administrador/consultor possui acesso completo.
- Cliente possui acesso apenas ao próprio ambiente.
- Conteúdo comercial e administrativo não é mostrado ao cliente.
- Notas internas não são compartilhadas.
- Histórico relevante é arquivado, não destruído.

## 6. Resultado

O principal aprendizado do projeto foi que **qualidade do processo e qualidade do dado são mais importantes que quantidade de funcionalidades**.

Esse raciocínio é diretamente aplicável a projetos Salesforce, especialmente em funções de Admin, Business Analyst e Functional Consultant.

## Competências demonstradas

**Business:** discovery, requirements, process mapping, prioritization, stakeholder perspective.

**Salesforce transferable:** data model thinking, RBAC, validation, workflows, dashboards, adoption, test scenarios.

**Product:** UX, iterative delivery, scope control, SaaS thinking, commercial validation.

**Technical:** HTML/CSS/JS, API/backend architecture, relational database concepts, authentication, testing.
