# Aplicação

## Servidor HTTP — `main.go`

- `main`: lê `ADDR` e `DATA_FILE` (`envOr`), abre o `Store`, registra as rotas e serve `web/` embutido (`webFS`).
- Rotas: `GET /api/tasks`, `POST /api/tasks`, `PATCH /api/tasks/{id}`, `DELETE /api/tasks/{id}`.
- `respond`: traduz `ErrNotFound` em 404, `ErrInvalid` em 400 e o resto em 500.
- `readJSON` limita o corpo a 1 MiB; `pathID` valida o id da URL.

## Armazenamento — `store.go`

- `Task`: `id`, `title`, `priority` (1 urgente a 4 baixa), `done`, `transferredTo` (nome de quem recebeu; vazio = está comigo), `createdAt`, `doneAt`.
- `Patch`: campos opcionais de `Store.Update`; `transferredTo` vazio traz a tarefa de volta.
- `Store`: tarefas em memória sob mutex; `Create`, `Update`, `Delete`, `List`.
- `save`: grava o arquivo inteiro em `.tmp` e renomeia; em erro, a mudança em memória é desfeita.
- Validação: `cleanTitle` (até 300 caracteres), `checkPriority`, nome até `maxNameLen` (100) com espaços normalizados.
- Formato do arquivo: `fileData` (`nextId`, `tasks`).

## Frontend — `web/index.html`

Página única, sem dependências, com CSS e JS embutidos.

- `render`: divide `tasks` em "A fazer" (não concluída e sem `transferredTo`), "Transferidas" e "Concluídas"; ordena por prioridade e data de criação; atualiza no título de cada grupo o total e a quantidade por prioridade (`setCount`) e o `datalist#people`.
- `applyCollapsed`: cada grupo tem um botão `button.toggle` (+/−) que oculta ou mostra sua lista; os grupos recolhidos ficam em `localStorage` (`taskmanager.collapsed`), por navegador.
- `taskItem`: monta a linha (caixa de conclusão, título, botões de transferência, prioridade, exclusão).
- `startTransfer`: campo de nome com sugestões; `knownPeople` deriva os nomes das tarefas existentes, sem lista própria persistida.
- `startEdit`: edição do título no lugar.
- `api`, `run`, `patch`: chamadas à API e exibição de erro em `#error`.

## Container — `Containerfile`

Build em `golang:1.24-alpine`, imagem final `scratch` com o binário estático; dados no volume `/data`. Comandos de build e execução no `README.md`.

## Validação

- `gofmt -l .` e `go vet ./...`.
- Sem testes automatizados: validar pela API com `curl` e pela tela, em um container separado do que guarda os dados reais (outra porta, sem o volume `taskmanager-data`).
