# IC Grifo

O Grifo ajuda a estudar documentos normativos, como contratos, editais e regulamentos,
e a conferir se bases de dados em CSV cumprem as regras desses documentos.

A pessoa grifa no documento os trechos que são regras. A IA interpreta cada trecho,
diz se ele pode ser verificado nas bases CSV e propõe a consulta. Nada entra no banco
de regras sem a aprovação da pessoa, e cada regra fica ligada ao trecho de onde saiu.
Depois, o sistema confere os registros do CSV e mostra quais cumprem a regra, quais
não cumprem e quais não têm evidência suficiente.

> **Situação em 17/12/2026:** o fluxo principal funciona de ponta a ponta com a API
> real: documento → grifo → regra aprovada → consulta → validação nos CSVs. A próxima
> etapa é a página de verificação de violações com gráficos. Detalhes em
> [Estado do projeto](#estado-do-projeto) e [Próximos passos](#próximos-passos).

## Sumário

- [Problema e objetivo](#problema-e-objetivo)
- [Como o sistema funciona](#como-o-sistema-funciona)
- [Estado do projeto](#estado-do-projeto)
- [Histórico do desenvolvimento](#histórico-do-desenvolvimento)
- [Decisões de projeto](#decisões-de-projeto)
- [Próximos passos](#próximos-passos)
- [Limitações conhecidas](#limitações-conhecidas)
- [Tecnologias](#tecnologias)
- [Organização do repositório](#organização-do-repositório)
- [Como executar](#como-executar)
- [Testes](#testes)
- [Documentação detalhada](#documentação-detalhada)

## Problema e objetivo

Documentos normativos, como portarias, editais e contratos, definem prazos, valores,
percentuais e condições. Conferir se os dados de um processo cumprem essas regras exige
ler o documento, interpretar cada regra e cruzá-la manualmente com planilhas.

O objetivo do projeto é apoiar esse trabalho sem tirar a decisão da pessoa:

1. A pessoa indica quais trechos do documento são regras.
2. A IA (Gemini) sugere a interpretação e a consulta correspondente nos CSVs.
3. A pessoa revisa, corrige e aprova. Só então a regra é gravada.
4. O sistema executa a verificação em Python/DuckDB, registro por registro, e guarda
   as evidências de cada resultado.

O cálculo do cumprimento não é feito pela IA. Ela interpreta textos e colunas; a
conferência dos registros é feita por código determinístico e pode ser repetida.

## Como o sistema funciona

```mermaid
flowchart LR
    CSV["Bases CSV"] --> COL["Tipos e significado das colunas"]
    DOC["PDF, HTML, texto ou link"] --> PDF["PDF e texto com coordenadas"]
    PDF --> GRIFO["Trecho grifado pela pessoa"]
    GRIFO --> IA["Gemini interpreta e propõe a regra e a consulta"]
    COL --> IA
    IA --> REG["Regra aprovada: verificável no CSV ou geral"]
    COL --> PLAN["Plano de verificação"]
    REG --> PLAN
    PLAN --> MOTOR["Conferência dos registros em Python"]
    MOTOR --> RES["Resultados e evidências"]
    REG --> REV["Revisão humana e conversa"]
```

O trabalho é organizado em **análises**. Uma análise reúne um ou mais documentos e uma
ou mais bases CSV. As regras pertencem ao documento de onde foram grifadas.

Há três conceitos diferentes, e a documentação usa esses nomes de maneira consistente:

| Conceito | O que é |
| --- | --- |
| **Aprovação** | A pessoa confirma que o trecho grifado é uma regra e aceita a interpretação. |
| **Busca** | A consulta que encontra os registros do CSV aos quais a regra se aplica. |
| **Validação** | A conferência do cumprimento da regra nesses registros, com evidências. |

As regras aprovadas são de dois tipos:

- **csv**: podem ser verificadas nas bases, pois têm uma consulta estruturada.
- **geral**: não dependem dos dados (por exemplo, uma regra de procedimento). São
  mantidas no banco de regras, mas não geram verificação automática.

Resultados inconclusivos fazem parte do funcionamento: uma regra sem evidência
suficiente nos CSVs não recebe uma aprovação automática. Os critérios estão no
[guia de validação](docs/validacao.md).

## Estado do projeto

Legenda: ✅ funcionando com a API real · 🟡 parcial ou demonstrativo · ⏳ planejado

| Área | Situação | Observação |
| --- | --- | --- |
| Cadastro, login e sessão | ✅ | Sessão por cookie, com cache no servidor. |
| Análises (agrupar documentos e bases) | ✅ | Histórico de análises e encerramento com limpeza de caches. |
| Entrada de documentos | ✅ | PDF, HTML, texto colado e link. Tudo é convertido para PDF com coordenadas do texto. |
| Leitor de PDF com busca e grifos | ✅ | Regras aparecem destacadas sobre a página. |
| Envio de bases CSV | ✅ | Processamento em segundo plano, retomada após interrupção e cache em DuckDB. |
| Tipos e significado das colunas | ✅ | Inferência automática dos tipos e interpretação das colunas pela IA, com confirmação. |
| Regras a partir de trechos grifados | ✅ | Painel de revisão do trecho, conversa com a IA e aprovação humana. |
| Consulta de cada regra | ✅ | Construtor visual, edição manual, SQL legível e sugestão de consulta pela IA. |
| Validação nos CSVs | ✅ | Prazos, valores e percentuais, com evidência por registro e paginação. |
| Conversa sobre o documento | ✅ | Restrita ao documento aberto; histórico salvo junto da regra. |
| Página de desempenho | ✅ | Tempo das requisições da API e simulação de leituras repetidas e simultâneas. |
| Idiomas | 🟡 | Português e inglês, com o idioma na URL. O painel de trechos ainda está só em português. |
| Base de regras (`/regras`) | 🟡 | Tela com dados de demonstração e busca simples por palavras. A busca semântica não está ativa. |
| Página de violações com gráficos | ⏳ | Próxima etapa. |

O backend tem 20 arquivos de teste, com cerca de 170 testes automatizados
(API, autenticação, conversores, CSV, consultas, validação, IA simulada e desempenho).

## Histórico do desenvolvimento

O histórico completo está no `git log`. Resumo por período:

| Período | Entregas |
| --- | --- |
| 15 a 20/10/2026 | Estrutura inicial: API FastAPI, interface Next.js, banco PostgreSQL, integração com o Gemini e extração de regras. |
| 24/10/2026 | Análises com várias bases CSV e vários documentos; conversores de HTML, texto e link; regras transformadas em consultas estruturadas; painéis ajustáveis e tabela de registros. |
| 27/10/2026 | Upload de CSVs grandes em segundo plano; interpretação das colunas pela IA; validação de prazos, valores e percentuais; evidências por registro; primeira versão da documentação em `docs/`. |
| 02 a 05/11/2026 | Caches de bases e de validação; rotação de chaves e controle de cota do Gemini; consultas paginadas com DuckDB; modo de demonstração sem IA (`LLM_MOCK`); SQL legível de cada consulta. |
| 09/11/2026 | **Mudança de abordagem:** as regras passam a vir só de trechos grifados e aprovados pela pessoa (ver [Decisões de projeto](#decisões-de-projeto)). |
| 19 a 26/11/2026 | Reorganização do backend em `app/processing/` por domínio; cache de sessões e de PDFs; interface em português e inglês; etapas do assistente como rotas; monitor de requisições; sugestão de consulta e histórico da conversa em cada regra. |

## Decisões de projeto

**Regras apenas a partir de grifos aprovados (novembro de 2026).** A primeira versão
pedia à IA que lesse o documento inteiro e extraísse todas as regras e consultas de uma
vez. Na revisão do projeto, as regras extraídas assim não eram utilizáveis: misturavam
trechos, perdiam condições e geravam consultas imprecisas. A abordagem foi substituída
pelo fluxo guiado:

1. A pessoa grifa um trecho no PDF.
2. A IA analisa só esse trecho e classifica a regra como `csv` ou `geral`.
3. A pessoa revisa e edita a interpretação e a consulta.
4. Só a aprovação grava a regra.

Com isso, cada regra pode ser rastreada até o trecho de origem e cada consulta foi vista
por uma pessoa. A ingestão dos CSVs foi aprovada na mesma revisão e foi mantida.
Consultas aprovadas não são regeneradas automaticamente.

**A IA interpreta, o código verifica.** O Gemini interpreta textos e colunas e propõe
planos. A conferência de cada registro é feita em Python e DuckDB, de modo que o mesmo
plano sobre os mesmos dados sempre dá o mesmo resultado.

**Evidência insuficiente não vira aprovação.** Quando falta coluna, valor ou
confirmação do significado de uma coluna, o resultado é inconclusivo, e não "cumpre".

## Próximos passos

1. **Página de verificação de violações**: reunir os resultados das regras aprovadas de
   uma análise, com gráficos por regra e por base e acesso aos registros que violam
   cada regra.
2. **Base de regras real**: ligar a tela `/regras` à API e ativar a busca semântica
   (as tabelas de embeddings já existem no banco).
3. **Tradução**: concluir a versão em inglês do painel de revisão de trechos.
4. **Deploy**: alinhar o `docker-compose.yml` de produção às variáveis atuais do Gemini.

## Limitações conhecidas

- PDFs digitalizados precisam de OCR antes do envio; o sistema lê apenas texto embutido.
- Páginas HTML que dependem de JavaScript podem exigir o envio do texto colado.
- `MAX_DATASET_ROWS` e `MAX_DATASET_COLUMNS` existem na configuração, mas não são
  aplicados no caminho atual de leitura dos CSVs.
- O `docker-compose.yml` de produção ainda usa nomes antigos de variáveis de IA. Veja
  [Desenvolvimento e operação](docs/desenvolvimento.md#deploy-existente).
- Não há fila de tarefas externa: o processamento em segundo plano roda no próprio
  processo da API.

## Tecnologias

| Parte | Tecnologias |
| --- | --- |
| Backend | Python 3.12, FastAPI, SQLAlchemy assíncrono, Alembic, PostgreSQL com pgvector, DuckDB, PyMuPDF |
| IA | Google Gemini, com modo simulado para testes e demonstração |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, TanStack Query/Table, pdf.js |
| Contrato | OpenAPI gerado pela API e tipos TypeScript gerados a partir dele |
| Armazenamento de arquivos | Disco local ou Supabase Storage |
| Ferramentas | uv, npm, Docker Compose, pytest, Ruff, ESLint |

## Organização do repositório

```text
ic-grifo/
├── backend/                 API FastAPI
│   ├── app/api/v1/          rotas (análises, documentos, autenticação, desempenho)
│   ├── app/processing/      regras de negócio, por domínio:
│   │   ├── ai/              chamadas ao Gemini e modo simulado
│   │   ├── datasets/        leitura dos CSVs, cache e consultas DuckDB
│   │   ├── documents/       conversores, texto do PDF e grifos
│   │   ├── rules/           consultas, validação e cumprimento
│   │   └── pipeline/        processamento em segundo plano
│   ├── app/db/              modelos do banco
│   ├── app/schemas/         contratos da API
│   ├── migrations/          migrations do Alembic (0001 a 0012)
│   └── tests/               testes automatizados
├── frontend/                interface Next.js
│   ├── src/app/[lang]/      páginas (assistente, regras, desempenho, login)
│   ├── src/components/      componentes React por área
│   └── src/lib/             cliente da API, hooks e idiomas
├── docs/                    documentação para estudar o projeto
└── scripts/dev-backend.mjs  inicialização da API em desenvolvimento
```

Os READMEs do [backend](backend/README.md) e do [frontend](frontend/README.md) trazem os
comandos de cada parte.

## Como executar

### Pré-requisitos

- Python 3.12 e [uv](https://docs.astral.sh/uv/)
- Node.js 22 ou mais recente e npm
- Docker, para o PostgreSQL local
- Uma chave da API do Gemini. Sem ela, use o modo de demonstração (abaixo).

### Primeira preparação

Na raiz do repositório, no PowerShell:

```powershell
npm ci
npm --prefix frontend ci

Copy-Item frontend/.env.example frontend/.env.local
Copy-Item backend/.env.example backend/.env

Push-Location backend
uv sync
Pop-Location
```

Em `backend/.env`, preencha `GEMINI_API_KEY` e confira `DATABASE_URL`. Em
`frontend/.env.local`, confira a URL da API (sem `/api/v1` no final).

### Iniciar

```powershell
npm run dev
```

O comando inicia a API e a interface. O script da API sobe o PostgreSQL no Docker
quando a configuração usa banco local e aplica as migrations antes de iniciar.

- Interface: http://localhost:3000
- API: http://localhost:8000/api/v1
- Documentação interativa da API: http://localhost:8000/docs
- Contrato OpenAPI: http://localhost:8000/openapi.json

### Modo de demonstração sem IA

Para apresentar ou testar sem chave do Gemini, defina `LLM_MOCK=true` em `backend/.env`.
A API passa a devolver respostas prontas da IA; o restante do sistema funciona normalmente.

### Roteiro curto de uso

1. Crie uma conta e entre.
2. No **Assistente**, envie uma ou mais bases CSV e aguarde o processamento.
3. Envie o documento normativo (PDF, HTML, texto ou link).
4. Selecione no PDF um trecho que seja uma regra e escolha analisá-lo.
5. Revise a interpretação e a consulta propostas pela IA e aprove a regra.
6. Valide as regras e abra os registros para ver as evidências de cada resultado.

## Testes

Os testes do backend precisam de um banco **dedicado**, pois a preparação apaga e
recria o esquema:

```powershell
Push-Location backend
$env:TEST_DATABASE_URL = "postgresql+asyncpg://postgres:postgres@localhost:54329/icgrifo_test"
uv run pytest
uv run ruff check app tests
Pop-Location

npm --prefix frontend run typecheck
npm --prefix frontend run lint
```

Os testes de IA usam respostas simuladas e não chamam o Gemini. Mais detalhes em
[Desenvolvimento e operação](docs/desenvolvimento.md#testes).

## Documentação detalhada

| Quero entender | Onde ler |
| --- | --- |
| Por onde começar a estudar o código | [Roteiro de leitura](docs/roteiro-de-leitura.md) |
| Como as partes se conectam | [Arquitetura e modelo de dados](docs/arquitetura.md) |
| O caminho de cada operação, com fluxogramas | [Fluxos do sistema](docs/fluxos.md) |
| O papel de cada arquivo do servidor | [Mapa do backend](docs/backend.md) |
| O papel de cada arquivo da interface | [Mapa do frontend](docs/frontend.md) |
| Como uma regra vira uma verificação | [Validação explicada com exemplos](docs/validacao.md) |
| Quais endpoints existem e quem os chama | [Referência da API](docs/api.md) |
| Como executar, configurar e investigar erros | [Desenvolvimento e operação](docs/desenvolvimento.md) |

O [índice da documentação](docs/README.md) também organiza a leitura por perguntas.
