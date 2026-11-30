# Mapa do repositório

Gestor de tarefas pessoal: servidor Go (biblioteca padrão) que serve uma página HTML embutida e uma API REST, com dados em arquivo JSON. Uma única área; o guia é [docs/architecture/app.md](../architecture/app.md).

| Intenção | Onde ler no guia | Arquivo |
|----------|------------------|---------|
| Mudar rota, status HTTP ou leitura de JSON | Servidor HTTP | `main.go` |
| Mudar campo de tarefa, validação ou persistência | Armazenamento | `store.go` |
| Mudar tela, seções, ordenação ou sugestões de nomes | Frontend | `web/index.html` |
| Mudar imagem ou execução no podman | Container | `Containerfile`, `README.md` |
| Validar uma mudança | Validação | — |

Não há testes automatizados nem dependências externas (`go.mod` sem `require`).
