# 🚀 Microservice Node.js Template v1.0.0

Template oficial para microserviços Node.js na Involves, pronto para produção, CI/CD, métricas, documentação e deploy em Kubernetes.

## 📑 Índice

- [Início Rápido](#-início-rápido)
- [O que está pronto neste template](#-o-que-está-pronto-neste-template)
- [Visão Geral da Arquitetura](#-visão-geral-da-arquitetura)
- [Requisitos](#-requisitos)
- [Como rodar localmente](#-como-rodar-localmente-npmnvm)
- [Estrutura dos principais arquivos](#-estrutura-dos-principais-arquivos)
- [Endpoints úteis](#-endpoints-úteis)
- [Customização](#-customização)
- [Build, Docker e Makefile](#-build-docker-e-makefile)
- [Stack Tecnológica](#-stack-tecnológica)
- [Exemplos de Uso](#-exemplos-de-uso)
- [Solução de Problemas](#-solução-de-problemas)
- [Considerações de Segurança](#-considerações-de-segurança)
- [Benchmarks de Desempenho](#-benchmarks-de-desempenho)

---
<a id="início-rápido"></a>
## ⚡ Início Rápido

Para criar um novo microserviço a partir deste template:

```sh
# Clone o repositório
git clone https://github.com/involves/microservice-node-template.git meu-novo-servico

# Entre no diretório
cd meu-novo-servico

# Remova o vínculo com o repositório original
rm -rf .git

# Inicialize um novo repositório
git init

# Instale as dependências
npm install

# Execute em modo desenvolvimento
npm run start:dev
```

Após estes passos, seu serviço estará disponível em `http://localhost:11000`.

---

<a id="o-que-está-pronto-neste-template"></a>
## 📋 O que está pronto neste template

- **Pipeline Buildkite**: Lint, testes, coverage, SonarCloud, build, release e deploy automatizados.
- **Kubernetes**: Manifests para deployment, service, ingress e scripts de deploy.
- **Métricas Prometheus**: Exposição automática via `/metrics`.
- **Documentação OpenAPI/Swagger**: Endpoint `/docs` pronto.
- **Handler de erros padrão**.
- **Integração com GitHub Packages**.
- **Makefile**: Comandos para build, test, lint, coverage, deploy, etc.
- **Dockerfile**: Multi-stage, seguro e eficiente.
- **PR Template**: Padronização de Pull Requests.

---

<a id="visão-geral-da-arquitetura"></a>
## 🏗️ Visão Geral da Arquitetura

Este template segue os princípios de arquitetura limpa (Clean Architecture) adaptados para microserviços Node.js, facilitando a manutenção e testabilidade do código.

### Camadas Principais:

```
Controllers → Services → Repositories → External Services
     ↑           ↑           ↑               ↑
     └─── Interfaces / Domain Objects ───────┘
```

### Decisões Arquiteturais:

- **TypeScript**: Segurança de tipos e melhor suporte a refatorações
- **Express**: Framework web leve e performático
- **Inversão de Dependências**: Usando interfaces para desacoplamento
- **Monitoramento**: Prometheus integrado para observabilidade
- **Documentação**: OpenAPI/Swagger para facilitar integrações

<!-- Considere adicionar um diagrama de arquitetura aqui -->

---

<a id="requisitos"></a>
## 💻 Requisitos

- [Node.js 22.14+](https://nodejs.org/)
- [NVM](https://github.com/nvm-sh/nvm) (opcional, mas recomendado)
- [Docker 19.03+](https://docs.docker.com/engine/install/) (apenas para build/deploy)

---

<a id="como-rodar-localmente-npmnvm"></a>
## 🚀 Como rodar localmente (npm/nvm)

```sh
nvm install
npm install
npm run build
npm start
```

### Modo desenvolvimento (hot reload)
```sh
nvm use
npm run start:dev
```

### Rodar testes
```sh
npm test
```

### Cobertura de testes
```sh
npm run coverage
```

### Lint (ESLint + TypeScript)
```sh
npm run lint
```

---

<a id="estrutura-dos-principais-arquivos"></a>
## 📂 Estrutura dos principais arquivos

- `src/` — Código-fonte do microserviço
  - `controllers/` — Handlers de requisições HTTP
  - `routes/` — Rotas de API
  - `services/` — Lógica de negócio
  - `repositories/` — Acesso a dados
  - `models/` — Modelos e interfaces
  - `middlewares/` — Middlewares Express
  - `config/` — Configurações do serviço
  - `utils/` — Funções utilitárias
  - `app.ts` — Configuração da aplicação Express
  - `server.ts` — Ponto de entrada
- `api.json` — Especificação OpenAPI
- `Dockerfile` — Build multi-stage para produção
- `Makefile` — Comandos automatizados
- `k8s/` — Manifests e scripts para Kubernetes
- `.buildkite/` — Pipeline CI/CD
- `.eslintrc` ou `eslint.config.mjs` — Configuração do ESLint
- `package.json` — Dependências e scripts

---

<a id="endpoints-úteis"></a>
## 🔌 Endpoints úteis

- **/healthz** — Health check (GET)
- **/metrics** — Métricas Prometheus (GET)
- **/docs** — Swagger UI (GET)

<!-- Considere adicionar screenshots do Swagger ou das métricas Prometheus aqui -->

---

<a id="customização"></a>
## 🔧 Customização

- **Renomeie o projeto**:  
  Substitua `template-project` por `nome-do-seu-projeto` nos seguintes arquivos:
  - `api.json`
  - `docker-compose.env`
  - `docker-compose.yml`
  - `Makefile`
  - `package.json`
  - `README.md`
  - `.buildkite/pipeline.yml`
  - `k8s/.env.production`
  - `k8s/.env.staging`

  
- **Configure o pipeline**:  
  Ajuste `.buildkite/pipeline.yml` conforme necessário.
  
- **Adapte o K8s**:  
  Edite os manifests em `k8s/` para refletir as necessidades do seu serviço.

---

<a id="dependências"></a>
## 🐳 Build, Docker e Makefile

> As instruções abaixo são opcionais e voltadas para build, deploy e integração contínua.

### Build da imagem Docker
```sh
make build
```

### Rodar localmente com Docker
```sh
make run
```

### Push para o registry configurado
```sh
make push
```

### Limpar containers/dependências
```sh
make clean
```

---

<a id="stack-tecnológica"></a>
## 🛠️ Stack Tecnológica

| Categoria | Tecnologia | Versão | Propósito |
|-----------|------------|--------|-----------|
| Runtime | Node.js | 22.14+ | Ambiente de execução JavaScript |
| Linguagem | TypeScript | 5.x | Tipagem estática e ferramentas modernas |
| Web Framework | Express | 4.x | Roteamento HTTP e middlewares |
| Documentação | Swagger/OpenAPI | 3.0 | Documentação da API |
| Métricas | Prometheus | - | Monitoramento e observabilidade |
| Container | Docker | 19.03+ | Containerização |
| Orquestração | Kubernetes | 1.24+ | Deployment em produção |
| CI/CD | Buildkite | - | Integração e deploy contínuos |
| Testes | Jest | 29.x | Framework de testes |
| Linting | ESLint | 8.x | Qualidade de código |

---

<a id="exemplos-de-uso"></a>
## 📝 Exemplos de Uso

### Exemplo básico de rota REST

```typescript
// src/controllers/example.controller.ts
import { Router } from 'express';
import { ExampleService } from '../services/example.service';

const router = Router();
const service = new ExampleService();

router.get('/examples', async (req, res, next) => {
  try {
    const result = await service.getAll();
    res.json(result);
  } catch (error) {
    next(error);
  }
});

export default router;
```

### Projetos que utilizam este template

- [Serviço de Autenticação](https://github.com/involves/auth-service)
- [API de Notificações](https://github.com/involves/notifications-api)

---

<a id="solução-de-problemas"></a>
## ❓ Solução de Problemas

### Problemas comuns

| Problema | Causa Possível | Solução |
|----------|----------------|---------|
| `Error: Cannot find module` | Módulos não instalados ou build não executado | Executar `npm install` e `npm run build` |
| Erro de porta em uso | Outro serviço usando a mesma porta | Alterar a porta através da variável dem ambiente `PORT` em `.env` |
| Falha no Docker build | Problemas de permissão ou configuração | Verificar logs com `docker build --no-cache -t myapp .` |
| Erro de autenticação no GitHub Packages | Token não configurado | Configurar `.npmrc` com token válido |

### FAQ

**P: Como altero a porta padrão do serviço?**
R: Configure a variável de ambiente `PORT` ou altere em `.env`.

**P: Como adiciono variáveis de ambiente ao serviço?**
R: Adicione-as no arquivo `.env` e carregue-as com `process.env`.

---

<a id="considerações-de-segurança"></a>
## 🔒 Considerações de Segurança

- **Dependências**: Execute regularmente `npm audit` para verificar vulnerabilidades
- **Variáveis de Ambiente**: Nunca armazene segredos no código; use variáveis de ambiente
- **Rate Limiting**: Considere implementar limitação de taxa para endpoints públicos
- **Validação**: Sempre valide entrada de usuários usando bibliotecas como Joi ou Zod
- **Headers de Segurança**: Utilize o pacote Helmet para configurar headers HTTP seguros

---

<a id="benchmarks-de-desempenho"></a>
## ⚡ Benchmarks de Desempenho

Para melhorar o desempenho:
- Considere implementar cache para operações frequentes
- Monitore regularmente os endpoints `/metrics` para identificar gargalos
- Aumente os recursos de CPU/memória nos manifestos Kubernetes conforme necessário

---# perfect-store-bonificator
