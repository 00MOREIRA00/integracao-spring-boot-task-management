# Roadmap de Documentação

Este documento lista a documentação complementar recomendada para o projeto **Task Management**. Ele parte dos documentos já existentes:

- [Visão geral do projeto](./project.md);
- [Especificação da API](./api-specification.md).

Os documentos abaixo não alteram o escopo funcional da primeira versão. Eles servem para tornar o desenvolvimento, a execução e a manutenção do projeto mais previsíveis.

## 1. Documentos recomendados

| Documento sugerido | Prioridade | Momento recomendado |
| --- | --- | --- |
| `development-guide.md` | Alta | Antes da primeira implementação |
| `database.md` | Alta | Junto com a configuração da persistência |
| `testing-strategy.md` | Média | Antes da criação dos testes |
| `architecture-decisions.md` | Média | Durante as primeiras decisões técnicas |

## 2. Guia de desenvolvimento

**Arquivo:** `docs/development-guide.md`

### Objetivo

Explicar como qualquer pessoa pode preparar o ambiente e executar o projeto localmente.

### Conteúdo esperado

- requisitos do ambiente, incluindo versão do Java;
- versão do Spring Boot e ferramentas utilizadas;
- como clonar e abrir o projeto;
- como executar a aplicação com o profile `local`;
- como executar os testes;
- como verificar a API usando cURL, Postman ou Swagger;
- como configurar as variáveis de ambiente;
- comandos úteis para desenvolvimento;
- convenções de branches, commits e pull requests, caso sejam adotadas.

### Critério de conclusão

Uma pessoa com o repositório recém-clonado consegue executar a aplicação e os testes seguindo apenas este documento.

## 3. Documentação do banco de dados

**Arquivo:** `docs/database.md`

### Objetivo

Registrar o modelo de persistência e as diferenças de configuração entre H2 e PostgreSQL.

### Conteúdo esperado

- tabela `tasks` e suas colunas;
- tipos, tamanhos, nulabilidade e valores padrão;
- chave primária e índices;
- estratégia de geração de UUID;
- estratégia de migrations, preferencialmente Flyway ou Liquibase;
- política para evolução e rollback do schema;
- configuração do banco no profile `local`;
- configuração do PostgreSQL nos profiles `homolog` e `prod`;
- convenção para nomes de tabelas e colunas;
- cuidados com diferenças entre H2 e PostgreSQL.

### Modelo inicial esperado

| Coluna | Tipo sugerido | Nulo | Regra |
| --- | --- | --- | --- |
| `id` | UUID | Não | Chave primária gerada pela aplicação. |
| `title` | VARCHAR(120) | Não | Título normalizado e validado. |
| `description` | VARCHAR(2000) | Sim | Descrição opcional. |
| `status` | VARCHAR(20) | Não | `PENDING`, `IN_PROGRESS` ou `COMPLETED`. |
| `created_at` | TIMESTAMP WITH TIME ZONE | Não | Data de criação em UTC. |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Não | Data da última alteração em UTC. |

### Critério de conclusão

É possível criar o schema de forma reproduzível em H2 e PostgreSQL, sem depender de alterações manuais no banco.

## 4. Estratégia de testes

**Arquivo:** `docs/testing-strategy.md`

### Objetivo

Definir como o comportamento da aplicação será validado em cada camada da arquitetura hexagonal.

### Conteúdo esperado

- testes unitários das regras do domínio;
- testes dos casos de uso com portas de saída simuladas;
- testes do adaptador REST;
- testes de integração com o repositório;
- testes de integração com H2;
- validação complementar com PostgreSQL;
- cenários de sucesso e erro para cada uma das cinco rotas;
- validação de status HTTP, payloads e formato de erros;
- critérios mínimos para considerar uma alteração pronta.

### Cenários mínimos

- criação com dados válidos;
- criação sem título, com título vazio e com título fora do limite;
- criação sem status, validando o padrão `PENDING`;
- busca de tarefa existente e inexistente;
- atualização completa e atualização de ID inexistente;
- rejeição de status inválido;
- remoção de tarefa existente e inexistente;
- listagem com registros e sem registros;
- garantia de que `id` e `createdAt` não são alterados pelo cliente.

### Critério de conclusão

Cada regra de negócio relevante possui pelo menos um teste automatizado, e as cinco rotas têm cobertura dos principais fluxos de sucesso e falha.

## 5. Registro de decisões de arquitetura

**Arquivo:** `docs/architecture-decisions.md`

### Objetivo

Registrar decisões técnicas importantes e seus motivos, evitando que escolhas arquiteturais fiquem apenas implícitas no código.

### Decisões iniciais a registrar

1. **Arquitetura hexagonal**: domínio independente de Spring, JPA e banco de dados.
2. **Identificador**: uso de UUID para tarefas.
3. **Persistência**: Spring Data JPA somente no adaptador de saída.
4. **Bancos por ambiente**: H2 no local e PostgreSQL em homologação e produção.
5. **Migrations**: escolha entre Flyway e Liquibase.
6. **Atualização**: uso de `PUT` como substituição dos campos editáveis.
7. **Erros**: formato único de erro para validação, recurso inexistente e falhas inesperadas.
8. **Datas**: armazenamento e exposição em UTC no formato ISO-8601.
9. **Listagem**: ordenação padrão por `createdAt` decrescente.

### Formato sugerido para cada decisão

```text
## ADR-001 — Título da decisão

### Status
Aceita | Em avaliação | Substituída

### Contexto
Qual problema ou necessidade motivou a decisão?

### Decisão
O que foi escolhido?

### Consequências
Quais benefícios, custos ou limitações a escolha traz?
```

### Critério de conclusão

As decisões que afetam a estrutura do código ou o contrato da API estão registradas com contexto e consequências.

## 6. Ordem recomendada de criação

1. Criar `development-guide.md` para padronizar a execução local.
2. Criar `database.md` e definir a ferramenta de migrations.
3. Criar `architecture-decisions.md` com as decisões técnicas iniciais.
4. Criar `testing-strategy.md` antes de implementar os testes.
5. Atualizar estes documentos sempre que uma decisão alterar o contrato, a persistência ou o fluxo de desenvolvimento.

## 7. O que não é necessário agora

Não é necessário criar, neste momento, documentação específica para autenticação, observabilidade avançada, deploy em cloud, paginação, usuários ou notificações, pois esses itens estão fora do escopo inicial definido em [project.md](./project.md).
