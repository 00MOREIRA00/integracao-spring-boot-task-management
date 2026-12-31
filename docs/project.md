# Projeto de gerenciamento de tarefas

## Objetivo

API REST para uma pessoa registrar o que precisa fazer, acompanhar pendências e concluir tarefas.

## Arquitetura em camadas

O projeto será organizado em camadas:

- `controller`: recebe requisições HTTP e devolve respostas;
- `service`: concentra os casos de uso e as regras de negócio;
- `repository`: realiza o acesso aos dados;
- `entity`: representa as tarefas persistidas;
- `dto`: define os dados de entrada e saída da API.

Não será utilizada arquitetura hexagonal, portas/adaptadores ou cache.

## Persistência e validação

O banco local será H2. Bean Validation será usada para validar os dados de entrada. O título é obrigatório; uma tentativa de salvar sem título retorna `400 Bad Request`.

Ao concluir uma tarefa, a aplicação marca o status como concluído e grava a data de conclusão.
