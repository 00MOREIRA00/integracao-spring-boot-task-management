# Task Management

## 1. Visão geral

O **Task Management** será uma API REST para gerenciamento de tarefas. O projeto tem como objetivo praticar a construção de uma aplicação Spring Boot com **arquitetura hexagonal** (também conhecida como Ports and Adapters), mantendo as regras de negócio independentes de frameworks, banco de dados e detalhes de infraestrutura.

Na primeira versão, a aplicação oferecerá um CRUD de tarefas com cinco operações HTTP:

- criar uma tarefa;
- buscar uma tarefa por identificador;
- atualizar uma tarefa;
- remover uma tarefa;
- listar todas as tarefas cadastradas.

O detalhamento dos endpoints, payloads, respostas e regras de negócio está em [Especificação da API](./api-specification.md).

## 2. Objetivos de aprendizagem

- aplicar separação clara entre domínio, casos de uso e infraestrutura;
- praticar inversão de dependência por meio de portas e adaptadores;
- desenvolver uma API REST consistente;
- trabalhar com persistência relacional em diferentes ambientes;
- manter o comportamento local simples de executar e próximo dos ambientes compartilhados.

## 3. Arquitetura hexagonal

O núcleo da aplicação deve ser organizado em torno do domínio e dos casos de uso, sem depender diretamente de Spring MVC, JPA ou de um banco específico.

### 3.1 Núcleo da aplicação

- **Domínio**: entidade `Task`, enumerações, validações e regras que não dependem de tecnologia.
- **Portas de entrada**: interfaces que representam os casos de uso, como criar, consultar, atualizar, remover e listar tarefas.
- **Portas de saída**: interfaces requeridas pelo domínio/aplicação, principalmente o repositório de tarefas.
- **Casos de uso**: orquestram as operações e aplicam as regras de negócio.

### 3.2 Adaptadores

- **Adaptador de entrada REST**: recebe requisições HTTP, converte DTOs e chama as portas de entrada.
- **Adaptador de saída de persistência**: implementa a porta de repositório usando Spring Data JPA.
- **Configuração**: faz a composição das dependências e mantém detalhes de framework fora do núcleo.

Uma organização inicial sugerida é:

```text
src/main/java/.../
├── domain/
├── application/
│   ├── port/in/
│   ├── port/out/
│   └── service/
├── adapter/
│   ├── in/web/
│   └── out/persistence/
└── config/
```

Os nomes dos pacotes podem ser ajustados durante a implementação, desde que a direção das dependências seja preservada: adaptadores dependem das portas; o domínio não depende dos adaptadores.

## 4. Ambientes e persistência

A aplicação terá três contextos de execução, definidos por profiles do Spring:

| Ambiente | Banco | Objetivo |
| --- | --- | --- |
| `local` | H2 | Desenvolvimento rápido, testes manuais e execução sem dependência externa. |
| `homolog` | PostgreSQL | Validação integrada em um ambiente semelhante à produção. |
| `prod` | PostgreSQL | Execução real da aplicação. |

### 4.1 Ambiente local

O profile `local` utilizará H2, preferencialmente em modo compatível com PostgreSQL quando possível. O banco poderá ser em memória para facilitar o início do projeto. O console do H2 pode ser habilitado apenas nesse ambiente.

Como o banco local pode ser recriado a qualquer momento, a configuração deve priorizar praticidade. Ainda assim, o schema deve ser gerenciado de forma reproduzível por migrações quando a persistência for implementada.

### 4.2 Homologação

O profile `homolog` utilizará PostgreSQL. A URL, o usuário, a senha e demais parâmetros devem ser fornecidos por variáveis de ambiente ou por um mecanismo seguro de configuração, nunca versionados no repositório.

Esse ambiente deve ser utilizado para validar migrações, consultas e comportamentos que possam diferir do H2.

### 4.3 Produção

O profile `prod` também utilizará PostgreSQL. A aplicação deve iniciar sem credenciais fixas no código e sem depender do console do H2. As configurações sensíveis serão injetadas pelo ambiente de execução.

Produção deve utilizar migrações versionadas, pool de conexões configurado, logs adequados e uma política explícita de backup e restauração do PostgreSQL.

### 4.4 Diretrizes de configuração

- O profile ativo deve ser explícito (`local`, `homolog` ou `prod`).
- As propriedades de conexão devem ser parametrizadas por variáveis de ambiente.
- H2 deve existir somente como suporte ao ambiente local e aos testes que escolherem esse banco.
- Homologação e produção devem usar PostgreSQL para evitar diferenças relevantes de dialeto e comportamento.
- Credenciais, tokens e senhas não devem ser commitados.

## 5. Escopo inicial e fora de escopo

### Incluído

- cadastro, consulta, alteração, remoção e listagem de tarefas;
- persistência relacional;
- validação de entrada;
- tratamento padronizado de erros;
- documentação do contrato HTTP.

### Fora do escopo inicial

- autenticação e autorização;
- usuários, equipes e atribuição de tarefas;
- paginação, filtros e ordenação avançados;
- notificações;
- anexos e comentários;
- auditoria detalhada e histórico de alterações.

Esses itens podem ser adicionados posteriormente sem comprometer a separação proposta pela arquitetura hexagonal.
