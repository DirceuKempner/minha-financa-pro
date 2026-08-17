# Deploy — GitHub + Vercel

## Estrutura

Este pacote já está pronto para deploy estático:

- `index.html` — demonstração pública
- `README.md` — apresentação do projeto
- `SALESFORCE_CASE_STUDY.md` — case para portfólio
- `vercel.json` — configuração de publicação

## GitHub

Crie um repositório público com nome sugerido:

`minha-financa-pro`

Descrição sugerida:

> Plataforma de gestão e acompanhamento financeiro — case de produto, processos, dados, permissões e UX.

Faça upload dos arquivos deste diretório para a branch `main`.

## Vercel

1. Entre na Vercel.
2. Clique em **Add New → Project**.
3. Importe o repositório `minha-financa-pro` do GitHub.
4. Framework Preset: **Other**.
5. Não é necessário Build Command.
6. Não é necessário Output Directory para este projeto estático.
7. Clique em **Deploy**.

Após o deploy, adicione a URL ao topo do `README.md`.

## Observação importante

Este deploy é a **demonstração de portfólio**, com dados fictícios.

Não utilize essa publicação estática para armazenar dados financeiros reais de clientes. O piloto real deve utilizar backend, autenticação, banco de dados, HTTPS e políticas operacionais de produção.
