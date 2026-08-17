# Minha Finança Pro

**Plataforma de gestão e acompanhamento financeiro orientada ao trabalho do consultor.**

Projeto autoral desenvolvido por **Dirceu Kempner** como estudo completo de produto: descoberta do problema, levantamento de requisitos, modelagem de processos, controle de acesso, experiência do usuário, automações, indicadores, testes e consolidação para um cenário SaaS.

> **Demonstração pública:** todos os clientes, valores, contatos e indicadores exibidos na versão de portfólio são fictícios. Nenhum dado real de cliente é utilizado.

## Problema de negócio

Consultores e planejadores financeiros precisam reunir informações que normalmente ficam espalhadas entre planilhas, aplicativos financeiros, mensagens, anotações de reunião e controles de tarefas.

O objetivo do Minha Finança Pro é concentrar o ciclo:

**cliente registra → consultor analisa → sistema sinaliza → consultor orienta → cliente executa → consultor acompanha a evolução**

## O que o projeto demonstra

- Descoberta e refinamento de requisitos
- Mapeamento de processos de negócio
- Modelagem de perfis, permissões e ambientes de cliente
- Dashboards e indicadores
- Gestão de clientes, reuniões e planos de ação
- Qualidade e integridade dos dados
- Separação entre informação interna e informação compartilhada
- Histórico e rastreabilidade
- Cenários financeiros e relatórios
- UX responsiva e acessibilidade
- Arquitetura SaaS e multiusuário
- Testes de regras de negócio e regressão

## Principais decisões de produto

Uma parte importante do projeto foi **reduzir risco de interpretação incorreta**, não simplesmente adicionar funcionalidades.

Exemplos:

- “Não informado” é diferente de “confirmado que não possui”.
- Indicadores financeiros são tratados como sinais, não diagnósticos absolutos.
- Notas internas do consultor são separadas do conteúdo mostrado ao cliente.
- Reuniões e ações são arquivadas em vez de apagadas.
- Cenários futuros deixam explícitas suas premissas.
- Saldo de conta usa data de referência para evitar dupla contagem.
- Dados desatualizados reduzem a confiança do diagnóstico.

## Tecnologias e arquitetura

A versão de portfólio é um **HTML standalone** para facilitar avaliação por recrutadores e demonstração pública.

A evolução do projeto também contempla uma arquitetura de produção com:

- Python / FastAPI
- SQLAlchemy
- PostgreSQL
- JWT + refresh session
- RBAC
- Multi-tenant / workspaces
- Audit logs
- PWA
- Docker
- HTTPS
- Backups
- Billing/SaaS foundation

> A demonstração pública não deve ser confundida com a infraestrutura de produção. Ela utiliza dados fictícios e serve para apresentação do produto e da experiência.

## Relação com Salesforce

Este projeto não foi desenvolvido em Salesforce. Ele é utilizado no portfólio para demonstrar competências transferíveis para funções como:

- Salesforce Administrator
- Salesforce Business Analyst
- Salesforce Functional Consultant

Competências demonstradas incluem:

- requirements gathering
- process mapping
- data quality
- role-based access
- workflow design
- dashboards and reporting
- user adoption
- stakeholder-oriented UX
- business rules
- testing and acceptance criteria

Veja o arquivo [`SALESFORCE_CASE_STUDY.md`](SALESFORCE_CASE_STUDY.md) para o estudo de caso detalhado.

## Executar localmente

Não é necessário instalar dependências.

1. Baixe o repositório.
2. Abra `index.html` no navegador.

## Deploy

O projeto está preparado para publicação estática na Vercel. Veja [`DEPLOY.md`](DEPLOY.md).

## Status

**v17.6 — Auditoria Final**

Neste estágio o produto está funcionalmente congelado para validação em uso real. Melhorias futuras devem ser orientadas por evidências do piloto, e não por expansão de escopo.

## Uso do código

Este repositório é disponibilizado para **avaliação de portfólio**. A publicação do código não concede autorização automática para uso comercial, redistribuição ou criação de produto derivado.
