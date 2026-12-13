# censoceeps

> *Integrante do ecossistema **MultiVerso IO · IO Santos Group** — documentação técnica mantida pelo **Agente CLIO** (`Pantheon IO · penta-spec-cli`).*

<div align="center">

**Bem-vindo ao **IO OS**, a plataforma oficial de pesquisa e inteligência do **Projeto Científico Ada Lovelace** do Centro Estadual de Educação Profissional (CEEP) de Seabra.**

![Version](https://img.shields.io/badge/version-2.0.0-4f46e5)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2023-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Tested-0A9EDC?logo=pytest&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-18+-61DAFB?logo=react&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![CLIO](https://img.shields.io/badge/CLIO_Docs-Pantheon_IO-059669)

</div>

---

## 📖 Sumário

- [Visão Geral](#-visão-geral)
- [Arquitetura & Fluxo](#-arquitetura--fluxo)
- [Stack & Tecnologias Reais](#-stack--tecnologias-reais)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Endpoints HTTP Detectados](#-endpoints-http-detectados)
- [Comandos CLI & Scripts](#-comandos-cli--scripts)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Documentação Completa (`docs/`)](#-documentação-completa-docs)
- [Como Executar Localmente](#-como-executar-localmente)
- [Testes & Qualidade](#-testes--qualidade)

---

## 🌟 Visão Geral

Bem-vindo ao **IO OS**, a plataforma oficial de pesquisa e inteligência do **Projeto Científico Ada Lovelace** do Centro Estadual de Educação Profissional (CEEP) de Seabra.

| Dimensão | Estado Mapeado no Repositório |
| :--- | :--- |
| **Stack Principal** | `Python + TypeScript` |
| **Versão** | `2.0.0` |
| **Base de Código** | `108` arquivo(s)-fonte · `8` arquivo(s) de teste |
| **Containerização** | Execução local nativa |
| **Endpoints / Scripts** | `2` rota(s) HTTP · `9` script(s) · `0` comando(s) CLI |

---

## 🏗️ Arquitetura & Fluxo

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["censoceeps (Python + TypeScript)"]
        api["api (1 arq.)"]
        cypress["cypress (5 arq.)"]
        dev_dist["dev-dist (3 arq.)"]
        netlify["netlify (1 arq.)"]
        scripts["scripts (11 arq.)"]
        sql["sql (16 arq.)"]
        src["src (94 arq.)"]
        testdriver["testdriver (1 arq.)"]
    end
    USER --> api
    api --> cypress
    cypress --> dev_dist
    dev_dist --> netlify
    netlify --> scripts
    scripts --> sql
    sql --> src
    src --> testdriver
```

---

## 🛠️ Stack & Tecnologias Reais

| Categoria / Tecnologia | Status no Repositório |
| :--- | :--- |
| **CSS3** | Detectado nos manifestos e código-fonte real |
| **HTML5** | Detectado nos manifestos e código-fonte real |
| **JavaScript** | Detectado nos manifestos e código-fonte real |
| **Node.js** | Detectado nos manifestos e código-fonte real |
| **Pytest** | Detectado nos manifestos e código-fonte real |
| **Python** | Detectado nos manifestos e código-fonte real |
| **React** | Detectado nos manifestos e código-fonte real |
| **Supabase** | Detectado nos manifestos e código-fonte real |
| **Tailwind CSS** | Detectado nos manifestos e código-fonte real |
| **TypeScript** | Detectado nos manifestos e código-fonte real |
| **Vite** | Detectado nos manifestos e código-fonte real |

---

## 📁 Estrutura de Pastas

| Módulo | Caminho | Arquivos | Docker | Papel Identificado |
| :--- | :--- | :---: | :---: | :--- |
| **api** | `api/` | 1 | Não | Módulo `api` |
| **cypress** | `cypress/` | 5 | Não | Módulo `cypress` |
| **dev-dist** | `dev-dist/` | 3 | Não | Módulo `dev-dist` |
| **docs** | `docs/` | 2 | Não | Módulo `docs` |
| **netlify** | `netlify/` | 1 | Não | Módulo `netlify` |
| **scripts** | `scripts/` | 11 | Não | Módulo `scripts` |
| **sql** | `sql/` | 16 | Não | Módulo `sql` |
| **src** | `src/` | 94 | Não | Módulo `src` |
| **testdriver** | `testdriver/` | 1 | Não | Módulo `testdriver` |

```text
censoceeps/
├── .agents/
│   └── skills/
├── .github/
│   └── workflows/
├── .netlify/
│   └── state.json
├── api/
│   └── index.js
├── cypress/
│   ├── e2e/
│   ├── fixtures/
│   └── support/
├── dev-dist/
│   ├── registerSW.js
│   ├── sw.js
│   └── workbox-7e5eb42b.js
├── docs/
│   ├── ARCHITECTURE.md
│   └── CONTRIBUTING.md
├── netlify/
│   └── functions/
├── public/
│   ├── docs/
│   ├── imgs/
│   ├── apple-touch-icon.png
│   ├── favicon.ico
│   ├── pwa-192x192.png
│   ├── pwa-512x512.png
│   ├── robots.txt
│   └── sitemap.xml
├── scripts/
│   ├── alunos_exemplo.example.json
│   ├── alunos_extraidos_unicos.json.local
│   ├── check_buckets.mjs
│   ├── check_db.cjs
│   ├── check_policies.mjs
│   ├── check_posts.mjs
│   ├── create_bucket.mjs
│   ├── create_test_users.cjs
│   ├── createUsers.mjs
│   ├── gerar_lista_final_alunos.py
│   ├── gerar_relatorio_acessos.js
│   ├── gerar_sql_alunos_escola.py
│   ├── importar_alunos.js
│   ├── listar_usuarios.js
│   ├── nomes_alunos_unicos.json.local
│   ├── nomes_alunos_unicos.txt.local
│   ├── processar_todos_alunos.py
│   ├── redefinir_feed_boas_vindas.js
│   ├── seed_users.js
│   ├── sincronizacao_total_definitiva.js
│   ├── test_insert.mjs
│   ├── test_rls.mjs
│   ├── test_upload.mjs
│   ├── testFeed.mjs
│   ├── testQuery.mjs
│   └── validate-build.js
├── sql/
│   ├── 04_projetos.sql
│   ├── 05_gamificacao.sql
│   └── ...
└── ...
```

---

## 🔌 Endpoints HTTP Detectados

| Método | Rota | Arquivo |
| :---: | :--- | :--- |
| `POST` | `/api/login` | `api/index.js` |
| `POST` | `/api/interview` | `api/index.js` |

---

## ⚡ Comandos CLI & Scripts

- `npm run dev` → `vite`
- `npm run build` → `node node_modules/esbuild/install.js && vite build`
- `npm run lint` → `tsc --noEmit`
- `npm run preview` → `vite preview`
- `npm run check` → `tsc --noEmit && vite build`
- `npm run test` → `vitest`
- `npm run test:run` → `vitest run`
- `npm run cy:open` → `cypress open`
- `npm run cy:run` → `cypress run`

---

## 🔐 Variáveis de Ambiente

Configure estas variáveis em um arquivo `.env` local (nunca versione segredos no Git):

```env
PORT=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_KEY=
SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_SUPABASE_URL=
```

---

## 📚 Documentação Completa (`docs/`)

| Guia | Descrição |
| :--- | :--- |
| [**docs/ARCHITECTURE.md**](docs/ARCHITECTURE.md) | Topologia do sistema, diagrama Mermaid, responsabilidades dos módulos e superfícies de integração. |
| [**docs/CONTRIBUTING.md**](docs/CONTRIBUTING.md) | Fluxo de contribuição, padrões de commit e checklist de validação Zero-Trust. |

---

## 💻 Como Executar Localmente

### Python

```bash
# 1. Crie e ative o ambiente virtual
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1 | Linux/macOS: source .venv/bin/activate

# 2. Instale as dependências
pip install -r requirements.txt  # ou pip install -e .
```

### Node.js / Frontend

```bash
npm install
npm run dev
```

---

## ✅ Testes & Qualidade

```bash
python -m pytest -v
penta-spec doctor -p .
```

---

<div align="center">
Desenvolvido por <b>IO Santos Group / MultiVerso IO</b> · Documentado pelo <b>Agente CLIO (Pantheon IO)</b> em 2026-12-13 23:16 UTC
</div>
