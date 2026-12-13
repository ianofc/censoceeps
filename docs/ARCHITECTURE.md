# Arquitetura Técnica — censoceeps

> **Versão:** `2.0.0` | **Stack Principal:** `Python + TypeScript`

## 1. Visão Topológica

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

## 2. Responsabilidade dos Módulos

### `api/`
- **Arquivos mapeados:** 1
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `api`

### `cypress/`
- **Arquivos mapeados:** 5
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `cypress`

### `dev-dist/`
- **Arquivos mapeados:** 3
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `dev-dist`

### `docs/`
- **Arquivos mapeados:** 2
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `docs`

### `netlify/`
- **Arquivos mapeados:** 1
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `netlify`

### `scripts/`
- **Arquivos mapeados:** 11
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `scripts`

### `sql/`
- **Arquivos mapeados:** 16
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `sql`

### `src/`
- **Arquivos mapeados:** 94
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `src`

### `testdriver/`
- **Arquivos mapeados:** 1
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `testdriver`

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 2
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 6

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*
