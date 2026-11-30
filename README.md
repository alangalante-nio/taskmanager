# taskmanager

Gestor de tarefas pessoal: criar tarefas, definir e alterar a prioridade (Urgente, Alta, Média, Baixa) e marcar como concluída. Uma tarefa pode ser transferida para outra pessoa: ela sai de "A fazer" e vai para a seção "Transferidas", e os nomes já usados são sugeridos durante a digitação. Backend em Go (só biblioteca padrão), frontend em uma única página HTML embutida no binário, dados em um arquivo JSON.

## Executar com podman

```powershell
podman build -t taskmanager .
```

```powershell
podman run -d --name taskmanager -p 127.0.0.1:8090:8080 -v taskmanager-data:/data taskmanager
```

Abra http://localhost:8090. As tarefas ficam no volume `taskmanager-data` e sobrevivem à recriação do container.

Parar e iniciar de novo:

```powershell
podman stop taskmanager
```

```powershell
podman start taskmanager
```

## Executar sem container

```powershell
go run .
```

Os dados ficam em `data/tasks.json`.

## Configuração

| Variável    | Padrão (container)  | Descrição                    |
|-------------|---------------------|------------------------------|
| `ADDR`      | `:8080`             | Endereço em que o servidor ouve |
| `DATA_FILE` | `/data/tasks.json`  | Arquivo onde as tarefas são salvas |

## API

| Método   | Caminho            | Corpo                                  |
|----------|--------------------|----------------------------------------|
| `GET`    | `/api/tasks`       | —                                      |
| `POST`   | `/api/tasks`       | `{"title": "...", "priority": 1-4}`    |
| `PATCH`  | `/api/tasks/{id}`  | qualquer de `title`, `priority`, `done`, `transferredTo` |
| `DELETE` | `/api/tasks/{id}`  | —                                      |

`transferredTo` é o nome de quem recebeu a tarefa (até 100 caracteres); enviar `""` traz a tarefa de volta.

Para agentes: comece por [docs/agent/repository-map.md](docs/agent/repository-map.md).
