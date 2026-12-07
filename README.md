# Todo List — Elixir + Phoenix LiveView

**Aluno:** José Nunes de Sousa Neto
**Tutorial original:** [Como Criar um App "Todo List" com Elixir e LiveView do Zero](https://lambdageo-edu.github.io/lambdageo-tutorials/elixir/)

## Descrição Breve

Aplicação de lista de tarefas (Todo List) construída de forma incremental para explorar a arquitetura **full-stack funcional reativa** do ecossistema Elixir com [Phoenix LiveView](https://hexdocs.pm/phoenix_live_view):

- **Framework Web:** Phoenix 1.8 + LiveView 1.1 — o estado da aplicação vive no servidor na BEAM VM e a interface é atualizada em tempo real via WebSockets (HEEx diffs), sem necessidade de escrever JavaScript manual.
- **Persistência de Dados:** [Ecto](https://hexdocs.pm/ecto) + SQLite3 (`ecto_sqlite3`), utilizando *schemas*, *migrations* versionadas e validação declarativa de dados com *changesets*.
- **Estilização e UI:** Tailwind CSS v4 integrado com componentes e temas do **daisyUI**.

Funcionalidades completas de CRUD reativo: criar tarefas com validação de campos obrigatórios, listar tarefas persistidas, alternar o estado de conclusão (*toggle complete*) e excluir tarefas com feedback visual via mensagens *flash*.

## Pré-requisitos

Certifique-se de ter instalado em sua máquina:

| Ferramenta | Versão Recomendada | Observação |
| :--- | :--- | :--- |
| **Erlang/OTP** | 26+ | Máquina virtual (BEAM) |
| **Elixir** | 1.17+ | Linguagem e ferramenta de build `mix` |
| **Node.js** | Opcional (18+) | Assets (esbuild/Tailwind) já são gerenciados pelo Mix |

## Como Rodar o Projeto

Siga os passos abaixo no terminal para baixar, configurar o banco de dados e executar a aplicação localmente:

```bash
# 1. Clone o repositório e entre na pasta do projeto
git clone https://github.com/ZuzaNeto/elixir_todo_list.git
cd elixir_todo_list

# 2. Instale as dependências do Elixir
mix deps.get

# 3. Crie o banco de dados SQLite e aplique as migrations
mix ecto.create
mix ecto.migrate

# 4. Inicie o servidor Phoenix
mix phx.server
```

(Dica: você também pode rodar `mix setup` para instalar dependências e compilar os assets de uma só vez).

Após iniciar o servidor, abra o navegador e acesse: [http://localhost:4000](http://localhost:4000).
