# Requirements Tracking
 
## Visão geral
 
Este projeto utiliza o sistema de Issues do GitHub como fonte única de requisitos.
Cada *Issue representa um requisito funcional* ou técnico do sistema.
 
A rastreabilidade é realizada através da integração entre:
 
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
 
## Estrutura de requisitos (Issue)
 
Cada requisito deve ser criado como uma Issue contendo:
 
- **Título** — descrição objetiva do requisito
- **Descrição** — contexto e detalhamento da funcionalidade
- **Critérios de aceitação** — condições mensuráveis para considerar o requisito concluído
- **Labels** — classificação por área de atuação
 
### Templates disponíveis
 
| Template | Link |
|---|---|
| Frontend | [frontend-task.md](https://github.com/DenariusData/API-5SEM/blob/b678293dd00cc2314e745633cd3d68002f89dc69/.github/ISSUE_TEMPLATE/frontend-task.md) |
| Backend | [backend-task.md](https://github.com/DenariusData/API-5SEM/blob/b678293dd00cc2314e745633cd3d68002f89dc69/.github/ISSUE_TEMPLATE/backend-task.md) |
| ETL | [etl-task.md](https://github.com/DenariusData/API-5SEM/blob/b678293dd00cc2314e745633cd3d68002f89dc69/.github/ISSUE_TEMPLATE/etl-task.md) |
 
### Labels
 
As Issues são classificadas pelas seguintes labels:
 
| Label | Issues abertas |
|---|---|
| ![Etl](https://img.shields.io/github/issues/DenariusData/API-5SEM/etl) | [Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Aetl) |
| ![Backend](https://img.shields.io/github/issues/DenariusData/API-5SEM/backend) | [Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Abackend) |
| ![Documentacion](https://img.shields.io/github/issues/DenariusData/API-5SEM/documentation) | [Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Adocumentation) |
| ![Frontend](https://img.shields.io/github/issues/DenariusData/API-5SEM/frontend) | [Ver Issues](https://github.com/DenariusData/API-5SEM/issues?q=state%3Aopen%20label%3Afrontend) |
 
> Labels podem ser gerenciadas [aqui](https://github.com/DenariusData/API-5SEM/labels).
 
---
 
## Rastreamento de implementação
A implementação de um requisito deve ser vinculada à Issue através de Pull Requests.
 

### Exemplo de PR 
```
feat: login page implementation
closes DenariusData/API-5SEM#12
```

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
4.  Criar Pull Request referenciando a Issue
5.  Após merge, Issue é fechada automaticamente
```
 
### Exemplo completo
```
Issue #12 → PR #20 → Commit abc1234
```