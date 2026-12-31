# Especificação da API

Base path: `/tarefas`  
Content-Type: `application/json`

## Caso de uso: lista de tarefas

Uma pessoa registra o que precisa fazer, acompanha as pendências e conclui cada tarefa.

## Modelo de tarefa

```json
{
  "id": 1,
  "titulo": "Estudar Spring Boot",
  "descricao": "Revisar arquitetura em camadas",
  "status": "PENDENTE",
  "dataConclusao": null
}
```

## Rotas

| Método | Rota | Comportamento |
| --- | --- | --- |
| `POST` | `/tarefas` | Cria uma tarefa com status `PENDENTE`. |
| `GET` | `/tarefas` | Lista todas as tarefas. |
| `GET` | `/tarefas/{id}` | Mostra uma tarefa específica. |
| `PUT` | `/tarefas/{id}` | Edita título e descrição. |
| `PATCH` | `/tarefas/{id}/status` | Conclui a tarefa e grava a data de conclusão. |
| `DELETE` | `/tarefas/{id}` | Remove a tarefa. |

## Regras

- `titulo` é obrigatório e não pode ser vazio;
- salvar sem título retorna `400 Bad Request`;
- toda tarefa nova começa como `PENDENTE`;
- concluir uma tarefa altera o status para `CONCLUIDA` e preenche `dataConclusao`;
- uma tarefa inexistente retorna `404 Not Found`;
- a remoção bem-sucedida retorna `204 No Content`.

### Exemplo de criação

`POST /tarefas`

```json
{
  "titulo": "Estudar Spring Boot",
  "descricao": "Revisar arquitetura em camadas"
}
```

### Exemplo de conclusão

`PATCH /tarefas/1/status`

O endpoint não precisa receber corpo. A resposta retorna a tarefa com `status: "CONCLUIDA"` e sua `dataConclusao`.
