## Visão geral
 
Este projeto utiliza o sistema de Issues do GitHub como fonte única de requisitos.
 
A rastreabilidade é realizada através da integração entre:
 
- Requisitos
- Issues
- Pull Requests
- Commits
- GitHub Projects
 
---
 
## Repositórios
 
O sistema é dividido em quatro repositórios:
 
| Repositório | Responsabilidade |
|---|---|
| [API-5SEM](https://github.com/DenariusData/API-5SEM) | Gestão de requisitos, backlog e documentação |
| [API-5SEM-FRONTEND](https://github.com/DenariusData/API-5SEM-FRONTEND) | Aplicação frontend |
| [API-5SEM-BACKEND](https://github.com/DenariusData/API-5SEM-BACKEND) | API e regras de negócio |
| [API-5SEM-ETL](https://github.com/DenariusData/API-5SEM-ETL) | Pipeline de processamento de dados |
 
> Todas as Issues (requisitos) são criadas no repositório [API-5SEM](https://github.com/DenariusData/API-5SEM).
 
---
 
## Estrutura das Issues
 
Cada issue deve ser criada contendo:
 
- **Título** — descrição objetiva do requisito
- **Descrição** — contexto e detalhamento da funcionalidade
- **Labels** — classificação por área de atuação
 
### Labels
 
As Issues são classificadas pelas seguintes labels:
 
| Label | Issues abertas |
|---|---|
| ![Etl](https://img.shields.io/github/issues/DenariusData/API-5SEM/etl) | [Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Aetl) |
| ![Backend](https://img.shields.io/github/issues/DenariusData/API-5SEM/backend) | [Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Abackend) |
| ![Documentacion](https://img.shields.io/github/issues/DenariusData/API-5SEM/documentation) | [Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Adocumentation) |
| ![Frontend](https://img.shields.io/github/issues/DenariusData/API-5SEM/frontend) | [Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Afrontend) |
 
> Labels podem ser gerenciadas [aqui](https://github.com/DenariusData/API-5SEM/labels).

### Field: Requirement

Cada Issue possui o field customizado **Requirement** no GitHub Projects, que indica o requisito funcional ou não funcional ao qual a Issue está vinculada.

**Requisitos Funcionais**

| Requisito | Issues |
|---|---|
| RF01 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF01) |
| RF02 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF02) |
| RF03 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF03) |
| RF04 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF04) |
| RF05 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF05) |
| RF04 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF04) |
| RF05 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF05) |
| RF06 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF06) |
| RF07 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF07) |
| RF08 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF08) |
| RF09 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF09) |
| RF10 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF10) |
| RF11 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF11) |
| RF12 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARF12) |

**Requisitos Não Funcionais**

| Requisito | Issues |
|---|---|
| RNF01 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARNF01) |
| RNF02 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARNF02) |
| RNF03 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARNF03) |
| RNF04 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARNF04) |
| RNF05 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARNF05) |
| RNF06 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARNF06) |
| RNF07 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARNF07) |
| RNF08 | [Ver Issues](https://github.com/orgs/DenariusData/projects/2/views/6?filterQuery=requirement%3ARNF08) |

> O field **Requirement** é gerenciado diretamente no [GitHub Projects](https://github.com/orgs/DenariusData/projects).
 
---
 
## Rastreamento de implementação

A implementação de um requisito deve ser vinculada à Issue através de Pull Requests.

### Padrão de PR

Como os PRs são abertos nos repositórios dos submodules (`FRONTEND`, `BACKEND`, `ETL`) e as Issues ficam no repositório principal (`API-5SEM`), é obrigatório usar a referência cross-repo no corpo do PR:

```
feat: login page implementation

closes DenariusData/API-5SEM#12
```

> **Importante:** usar apenas o link da Issue **não** fecha a Issue automaticamente. É obrigatório usar a palavra-chave `closes` seguida da referência.

Quando o PR é aprovado e mergeado:
- a Issue é **fechada automaticamente**
- o GitHub mantém o **histórico de rastreabilidade**
 
### Fluxo completo
```
Issue (requisito) → Pull Request → Commit
```
 
---
 
## Gerenciamento do backlog
 
O backlog é gerenciado através do **GitHub Projects**, utilizando um board Kanban com as seguintes colunas:
 
| Coluna | Descrição |
|---|---|
| `Backlog` | Requisitos identificados, aguardando priorização |
| `Ready` | Prontos para desenvolvimento |
| `In Progress` | Em desenvolvimento |
| `Review` | Aguardando revisão via Pull Request |
| `Done` | Concluídos e mergeados |

### Workflows automáticos

O Project utiliza os seguintes workflows nativos do GitHub Projects para mover os cards automaticamente:

| Workflow | Gatilho | Ação |
|---|---|---|
| **Pull request linked to issue** | PR aberto com `closes #N` | Move para `In progress` |
| **Item closed** | Issue fechada após merge | Move para `Done` |
| **Pull request merged** | PR mergeado | Move para `Done` |
| **Item added to project** | Issue adicionada ao project | Move para `Backlog` |
| **Auto-add to project** | Issue criada no repositório | Adiciona ao project automaticamente |
| **Code review approved** | PR aprovado | Move para Arppoved |
| **Code changes requested** | Solicitação de mudanças no PR | Move para In review (para caso esteja Approved) |


> Os workflows são configurados em **Settings → Workflows** no GitHub Projects.
 
---
 
## Benefícios do modelo adotado
Este modelo permite:
- [x] Rastreabilidade completa de requisitos
- [x] Histórico de implementação vinculado ao código
- [x] Organização e priorização do backlog
- [x] Colaboração estruturada entre desenvolvedores
 
> Além disso, **evita duplicação de documentação**, pois os requisitos ficam diretamente vinculados ao código.
 
---
 
## Fluxo de desenvolvimento
```
1.  Criar Issue (requisito)
2.  Adicionar labels e incluir no Project
3.  Criar branch relacionada ao requisito
4.  Criar Pull Request referenciando a Issue com "closes DenariusData/API-5SEM#N"
5.  Após merge, Issue é fechada automaticamente e card vai para Done
```
 
### Exemplo completo
![github_projects_workflows](https://github.com/user-attachments/assets/d2eb9ee1-45a6-4011-8f6e-9a5bc9d7bd4c)
