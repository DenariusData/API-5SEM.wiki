<html><head></head><body><h1>Rastreamento de Requisitos</h1>
<h2>Visão geral</h2>
<p>Este projeto utiliza o sistema de Issues do GitHub como fonte única de requisitos.</p>
<p>A rastreabilidade é realizada através da integração entre:</p>
<ul>
<li>Issues</li>
<li>Field <strong>Requirement</strong> no GitHub Projects</li>
<li>Pull Requests</li>
<li>Commits</li>
</ul>
<hr>
<h2>Repositórios</h2>

Repositório | Responsabilidade
-- | --
API-5SEM | Gestão de requisitos, backlog e documentação
API-5SEM-FRONTEND | Aplicação frontend
API-5SEM-BACKEND | API e regras de negócio
API-5SEM-ETL | Pipeline de processamento de dados


<blockquote>
<p>Configurados em <strong>Settings → Workflows</strong> no GitHub Projects.</p>
</blockquote>
<hr>
<h2>Fluxo de desenvolvimento</h2>
<pre><code>1. Criar Issue com labels e field Requirement
2. Issue é adicionada automaticamente ao Project (Backlog)
3. Criar branch relacionada
4. Criar PR referenciando "closes DenariusData/API-5SEM#N"
5. Após merge, Issue é fechada e card vai para Done
</code></pre></body></html># Rastreamento de Requisitos

## Visão geral

Este projeto utiliza o sistema de Issues do GitHub como fonte única de requisitos.

A rastreabilidade é realizada através da integração entre:

- Issues
- Field **Requirement** no GitHub Projects
- Pull Requests
- Commits

---

## Repositórios

| Repositório | Responsabilidade |
|---|---|
| [[API-5SEM](https://github.com/DenariusData/API-5SEM)](https://github.com/DenariusData/API-5SEM) | Gestão de requisitos, backlog e documentação |
| [[API-5SEM-FRONTEND](https://github.com/DenariusData/API-5SEM-FRONTEND)](https://github.com/DenariusData/API-5SEM-FRONTEND) | Aplicação frontend |
| [[API-5SEM-BACKEND](https://github.com/DenariusData/API-5SEM-BACKEND)](https://github.com/DenariusData/API-5SEM-BACKEND) | API e regras de negócio |
| [[API-5SEM-ETL](https://github.com/DenariusData/API-5SEM-ETL)](https://github.com/DenariusData/API-5SEM-ETL) | Pipeline de processamento de dados |

> Todas as Issues são criadas no repositório [[API-5SEM](https://github.com/DenariusData/API-5SEM)](https://github.com/DenariusData/API-5SEM).

---

## Estrutura das Issues

Cada issue deve conter:

- **Título** — descrição objetiva do requisito
- **Descrição** — contexto e detalhamento da funcionalidade
- **Labels** — classificação por área de atuação
- **Requirement** — field que vincula a issue ao requisito

### Labels

| Label | Issues abertas |
|---|---|
| ![Etl](https://img.shields.io/github/issues/DenariusData/API-5SEM/etl) | [[Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Aetl)](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Aetl) |
| ![Backend](https://img.shields.io/github/issues/DenariusData/API-5SEM/backend) | [[Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Abackend)](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Abackend) |
| ![Documentation](https://img.shields.io/github/issues/DenariusData/API-5SEM/documentation) | [[Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Adocumentation)](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Adocumentation) |
| ![Frontend](https://img.shields.io/github/issues/DenariusData/API-5SEM/frontend) | [[Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Afrontend)](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Afrontend) |

> Labels podem ser gerenciadas [[aqui](https://github.com/DenariusData/API-5SEM/labels)](https://github.com/DenariusData/API-5SEM/labels).

---

## Field: Requirement

Cada Issue possui o field customizado **Requirement** (Single Select) no GitHub Projects, que indica o requisito funcional ou não funcional ao qual está vinculada.

- **Cadastro de requisitos:** [[Settings → Requirement](https://github.com/orgs/DenariusData/projects/2/settings/fields/266121733)](https://github.com/orgs/DenariusData/projects/2/settings/fields/266121733)
- **View de rastreabilidade:** [[Requirement View](https://github.com/orgs/DenariusData/projects/2/views/7)](https://github.com/orgs/DenariusData/projects/2/views/7)

Cada opção do field contém o ID do requisito e sua descrição completa.

### Requisitos Funcionais

| Requisito | Issues |
|---|---|
| RF01 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF01)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF01) |
| RF02 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF02)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF02) |
| RF03 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF03)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF03) |
| RF04 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF04)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF04) |
| RF05 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF05)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF05) |
| RF06 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF06)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF06) |
| RF07 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF07)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF07) |
| RF08 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF08)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF08) |
| RF09 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF09)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF09) |
| RF10 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF10)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF10) |
| RF11 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF11)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF11) |
| RF12 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF12)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARF12) |

### Requisitos Não Funcionais

| Requisito | Issues |
|---|---|
| RNF01 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF01)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF01) |
| RNF02 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF02)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF02) |
| RNF03 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF03)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF03) |
| RNF04 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF04)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF04) |
| RNF05 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF05)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF05) |
| RNF06 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF06)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF06) |
| RNF07 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF07)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF07) |
| RNF08 | [[Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF08)](https://github.com/orgs/DenariusData/projects/2/views/7?filterQuery=requirement%3ARNF08) |

---

## Rastreamento de implementação

A implementação é vinculada à Issue através de Pull Requests com referência cross-repo:

```
feat: login page implementation

closes DenariusData/API-5SEM#12
```

> Usar apenas o link da Issue **não** fecha automaticamente. É obrigatório usar `closes` seguida da referência.

Quando o PR é mergeado:
- A Issue é **fechada automaticamente**
- O GitHub mantém o **histórico de rastreabilidade**

### Fluxo completo

```
Requisito (field) → Issue → Pull Request → Commit
```

---

## Gerenciamento do backlog

O backlog é gerenciado no **GitHub Projects** com board Kanban:

| Coluna | Descrição |
|---|---|
| `Backlog` | Requisitos identificados, aguardando priorização |
| `Ready` | Prontos para desenvolvimento |
| `In Progress` | Em desenvolvimento |
| `Review` | Aguardando revisão via Pull Request |
| `Done` | Concluídos e mergeados |

### Workflows automáticos

| Workflow | Gatilho | Ação |
|---|---|---|
| **Auto-add to project** | Issue criada no repositório | Adiciona ao project |
| **Item added to project** | Issue adicionada ao project | Move para `Backlog` |
| **Pull request linked to issue** | PR aberto com `closes #N` | Move para `In Progress` |
| **Code review approved** | PR aprovado | Move para `Approved` |
| **Code changes requested** | Mudanças solicitadas no PR | Move para `In Review` |
| **Pull request merged** | PR mergeado | Move para `Done` |
| **Item closed** | Issue fechada após merge | Move para `Done` |

> Configurados em **Settings → Workflows** no GitHub Projects.

---

## Fluxo de desenvolvimento

```
1. Criar Issue com labels e field Requirement
2. Issue é adicionada automaticamente ao Project (Backlog)
3. Criar branch relacionada
4. Criar PR referenciando "closes DenariusData/API-5SEM#N"
5. Após merge, Issue é fechada e card vai para Done
```