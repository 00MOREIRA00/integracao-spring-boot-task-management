# Especificação da API — Task Management

## 1. Informações gerais

- **Estilo**: REST/JSON
- **Recurso principal**: `tasks`
- **Base path**: `/api/v1`
- **Content-Type**: `application/json`
- **Identificador**: UUID

A versão inicial possui exatamente cinco rotas, cobrindo o CRUD completo e a listagem de todas as tarefas.

## 2. Modelo de tarefa

```json
{
  "id": "b7c4d7a6-3a89-4d7e-8dd0-1b4f2e2d5a10",
  "title": "Estudar arquitetura hexagonal",
  "description": "Revisar portas, adaptadores e inversão de dependência.",
  "status": "PENDING",
  "createdAt": "2026-12-31T20:00:00Z",
  "updatedAt": "2026-12-31T20:00:00Z"
}
```

### Campos

| Campo | Tipo | Obrigatório | Observação |
| --- | --- | --- | --- |
| `id` | UUID | resposta | Gerado pela aplicação e imutável. |
| `title` | string | criação/atualização | Obrigatório, entre 3 e 120 caracteres. |
| `description` | string | não | Opcional, no máximo 2.000 caracteres. |
| `status` | enum | não na criação | `PENDING`, `IN_PROGRESS` ou `COMPLETED`. O padrão é `PENDING`. |
| `createdAt` | ISO-8601 | resposta | Definido na criação e imutável. |
| `updatedAt` | ISO-8601 | resposta | Atualizado sempre que a tarefa for alterada. |

## 3. Rotas

### 3.1 Criar tarefa

```http
POST /api/v1/tasks
```

Request:

```json
{
  "title": "Estudar arquitetura hexagonal",
  "description": "Revisar portas, adaptadores e inversão de dependência.",
  "status": "PENDING"
}
```

Regras:

- `title` é obrigatório e não pode ser vazio;
- espaços nas extremidades devem ser removidos antes da validação e persistência;
- `status` é opcional e assume `PENDING` quando não informado;
- `id`, `createdAt` e `updatedAt` são gerados pela aplicação;
- o status informado deve ser um valor válido do enum.

Resposta de sucesso: `201 Created`, com a tarefa criada no corpo. O header `Location` deve apontar para `/api/v1/tasks/{id}`.

### 3.2 Buscar tarefa por ID

```http
GET /api/v1/tasks/{id}
```

Regras:

- `{id}` deve ser um UUID válido;
- quando a tarefa existir, retornar `200 OK`;
- quando não existir, retornar `404 Not Found`.

Resposta de sucesso: `200 OK`, com a tarefa no corpo.

### 3.3 Atualizar tarefa

```http
PUT /api/v1/tasks/{id}
```

Request:

```json
{
  "title": "Estudar arquitetura hexagonal — revisão",
  "description": "Concluir a revisão e documentar os aprendizados.",
  "status": "IN_PROGRESS"
}
```

Regras:

- a operação é uma substituição completa dos campos editáveis;
- `title` continua obrigatório;
- `description` pode ser omitida ou nula para representar ausência de descrição;
- `status` deve ser informado e válido;
- `id` e `createdAt` não podem ser alterados;
- `updatedAt` deve ser atualizado;
- se o ID não existir, retornar `404 Not Found`.

Resposta de sucesso: `200 OK`, com a tarefa atualizada no corpo.

### 3.4 Remover tarefa

```http
DELETE /api/v1/tasks/{id}
```

Regras:

- `{id}` deve ser um UUID válido;
- quando a tarefa existir, ela deve ser removida;
- quando não existir, retornar `404 Not Found`.

Resposta de sucesso: `204 No Content`, sem corpo.

### 3.5 Listar todas as tarefas

```http
GET /api/v1/tasks
```

Regras:

- retornar todas as tarefas persistidas;
- retornar uma lista vazia quando não houver tarefas;
- a ordenação padrão deve ser por `createdAt` decrescente, mostrando as mais recentes primeiro;
- a resposta inicial não terá paginação nem filtros.

Resposta de sucesso: `200 OK`.

Exemplo:

```json
[
  {
    "id": "b7c4d7a6-3a89-4d7e-8dd0-1b4f2e2d5a10",
    "title": "Estudar arquitetura hexagonal",
    "description": "Revisar portas, adaptadores e inversão de dependência.",
    "status": "PENDING",
    "createdAt": "2026-12-31T20:00:00Z",
    "updatedAt": "2026-12-31T20:00:00Z"
  }
]
```

## 4. Códigos de resposta

| Status | Situação |
| --- | --- |
| `200 OK` | Consulta ou atualização concluída. |
| `201 Created` | Tarefa criada. |
| `204 No Content` | Tarefa removida com sucesso. |
| `400 Bad Request` | JSON inválido, UUID inválido ou erro de validação. |
| `404 Not Found` | Tarefa não encontrada. |
| `415 Unsupported Media Type` | Content-Type não suportado. |
| `500 Internal Server Error` | Erro inesperado não tratado. |

## 5. Formato de erro

Os erros devem ter um formato consistente:

```json
{
  "timestamp": "2026-12-31T20:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "A requisição possui campos inválidos.",
  "path": "/api/v1/tasks",
  "details": [
    {
      "field": "title",
      "message": "deve ter entre 3 e 120 caracteres"
    }
  ]
}
```

Para `404`, a mensagem deve identificar que a tarefa não foi encontrada, sem expor detalhes internos da persistência.

## 6. Regras de negócio consolidadas

1. Toda tarefa possui um UUID único.
2. O título é obrigatório, deve ser normalizado com `trim` e não pode ser composto apenas por espaços.
3. O status inicial padrão é `PENDING`.
4. Os únicos status válidos são `PENDING`, `IN_PROGRESS` e `COMPLETED`.
5. Datas de criação e atualização devem ser geradas pelo servidor em UTC.
6. O cliente não pode definir ou alterar `id`, `createdAt` e `updatedAt`.
7. Operações sobre um ID inexistente devem retornar `404`.
8. A listagem deve ser determinística, ordenada pela data de criação mais recente.

## 7. Persistência e arquitetura

O caso de uso não deve conhecer JPA, Hibernate ou PostgreSQL. A aplicação deve definir uma porta de saída para persistência de tarefas, e o adaptador JPA deve implementá-la. O adaptador REST também deve depender das portas de entrada, evitando que o controller contenha regras de negócio.

O contrato HTTP acima é independente do banco: o ambiente local usará H2, enquanto homologação e produção usarão PostgreSQL, conforme descrito em [Visão geral do projeto](./project.md).

## 8. Critérios de aceite

- As cinco rotas respondem conforme os métodos, paths e status descritos.
- A validação rejeita títulos ausentes, vazios ou fora do limite.
- Uma tarefa criada sem status é persistida como `PENDING`.
- IDs inexistentes retornam `404` em busca, atualização e remoção.
- A remoção retorna `204` sem corpo.
- A listagem retorna `200` e lista vazia quando não existem registros.
- A mesma aplicação pode ser executada localmente com H2 e nos ambientes compartilhados com PostgreSQL apenas pela configuração do profile.
