# Todo List — Elixir + Phoenix LiveView

**Aluno:** José Nunes de Sousa Neto
**Tutorial original:** [Como Criar um App "Todo List" com Elixir e LiveView do Zero](https://lambdageo-edu.github.io/lambdageo-tutorials/elixir/)

## Descrição Breve

Aplicação de lista de tarefas (Todo List) construída de forma incremental para explorar a arquitetura **full-stack funcional reativa** do ecossistema Elixir com [Phoenix LiveView](https://hexdocs.pm/phoenix_live_view):

- **Framework Web:** Phoenix 1.8 + LiveView 1.1 — o estado da aplicação vive no servidor na BEAM VM e a interface é atualizada em tempo real via WebSockets (HEEx diffs), sem necessidade de escrever JavaScript manual.
- **Persistência de Dados:** [Ecto](https://hexdocs.pm/ecto) + SQLite3 (`ecto_sqlite3`), utilizando *schemas*, *migrations* versionadas e validação declarativa de dados com *changesets*.
- **Estilização e UI:** Tailwind CSS v4 integrado com componentes e temas do **daisyUI**.

Funcionalidades completas de CRUD reativo: criar tarefas com validação de campos obrigatórios, listar tarefas persistidas, alternar o estado de conclusão (*toggle complete*) e excluir tarefas com feedback visual via mensagens *flash*.
