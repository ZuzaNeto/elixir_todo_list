# Todo List — Elixir + Phoenix LiveView

## Descrição Breve

Aplicação de lista de tarefas (Todo List) construída de forma incremental para explorar a arquitetura **full-stack funcional reativa** do ecossistema Elixir com [Phoenix LiveView](https://hexdocs.pm/phoenix_live_view):

- **Framework Web:** Phoenix 1.8 + LiveView 1.1 — o estado da aplicação vive no servidor na BEAM VM e a interface é atualizada em tempo real via WebSockets (HEEx diffs), sem necessidade de escrever JavaScript manual.
- **Persistência de Dados:** [Ecto](https://hexdocs.pm/ecto) + SQLite3 (`ecto_sqlite3`), utilizando *schemas*, *migrations* versionadas e validação declarativa de dados com *changesets*.
- **Estilização e UI:** Tailwind CSS v4 integrado com componentes e temas do **daisyUI**.

Funcionalidades completas de CRUD reativo: criar tarefas com validação de campos obrigatórios, listar tarefas persistidas, alternar o estado de conclusão (*toggle complete*) e excluir tarefas com feedback visual via mensagens *flash*.

---

## 🎥 Vídeo de Apresentação e Demonstração

**▶️ [Assista à demonstração completa no YouTube](https://youtu.be/ZtqDaVPltIc?is=EJVbwY6Ockoa0i2P)**

---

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

## Estrutura Principal do Projeto

| Arquivo / Diretório | Papel na Arquitetura |
| :--- | :--- |
| `lib/elixir_todo_list_web/live/todo_live.ex` | Módulo **LiveView** principal (gerencia o estado no `socket`, eventos `handle_event/3` e template HEEx em `render/1`) |
| `lib/elixir_todo_list/task.ex` | **Schema Ecto** `Task` e função `changeset/2` para validação e cast de atributos |
| `lib/elixir_todo_list/repo.ex` | Configuração do repositório `Ecto.Repo` conectado ao SQLite3 |
| `priv/repo/migrations/` | **Migrations** responsáveis pela criação da tabela `tasks` no banco de dados |
| `lib/elixir_todo_list_web/components/layouts/root.html.heex` | Layout base HTML com configuração de tema do **daisyUI** (`data-theme="light"`) |

## 👥 Créditos

**Alunos:**

- **José Nunes de Sousa Neto** — Matrícula: **20250071231**
- **Leônidas Ferreira da Silva Serra** — Matrícula: **20250013514**

**Disciplina:** EECP0047 - TÓPICOS EM ENGENHARIA DA COMPUTAÇÃO II - INTRODUÇÃO A PROGRAMAÇÃO FUNCIONAL 

**Professor:** Prof. Dr. Sergio Souza Costa  

**Instituição:** UFMA — Universidade Federal do Maranhão  

**Semestre:** 2026.2

---

<div align="center">

**Este repositório possui fins acadêmicos.**

</div>

---
