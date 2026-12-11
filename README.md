# 🚀 taskctl & Task Lit: a self-hosted task manager in Go

A small, self-hosted task manager written in Go. One server process stores tasks in
SQLite and exposes them three ways:

- a **REST API** (standard library `net/http`, bearer-token protected),
- a **web UI** built with [htmx](https://htmx.org/), installable as a **PWA** on desktop and mobile,
- a **CLI and terminal UI** (`taskctl`) powered by [Cobra](https://github.com/spf13/cobra) and Charm's [Bubble Tea](https://github.com/charmbracelet/bubbletea).

It runs on a VPS behind Caddy, so the same task list is available from the
browser, a phone and the terminal.

<p>
  <img src="docs/screenshots/web-filtered-tasks.png" alt="Web UI showing tasks filtered by the work group" width="49%">
  <img src="docs/screenshots/tui-all-tasks.png" alt="taskctl TUI listing all tasks" width="49%">
</p>

---

## ✨ Features

- **REST API backend**: standard-library routing (method + wildcard patterns), SQLite persistence.
- **Bearer-token authentication**: every task endpoint requires `Authorization: Bearer <token>`, checked in constant time.
- **Web UI / PWA**: add, toggle, delete and filter tasks from the browser; installable thanks to a web manifest and service worker. All assets are embedded in the server binary.
- **Groups**: organize tasks into categories (e.g. `work`, `perso`, `devops`) and filter any view by group.
- **Dynamic task ID remapping**: task IDs are re-indexed (`1..N`) after a deletion.
- **CLI**: full Cobra subcommand suite (`list`, `add`, `done`, `delete`, `group`, `tui`).
- **TUI**: full-screen interactive terminal view with keyboard navigation, inline task creation and a group filter menu.

---

## 📁 Project structure

```text
.
├── cmd/
│   ├── server/             # REST API + web UI server entrypoint
│   │   ├── main.go
│   │   └── main_test.go
│   └── taskctl/            # CLI / TUI application entrypoint
│       └── main.go
├── internal/
│   ├── client/             # HTTP API client used by CLI and TUI
│   │   └── client.go
│   ├── command/            # Cobra command definitions
│   │   ├── root.go
│   │   ├── list.go
│   │   ├── add.go
│   │   ├── done.go
│   │   ├── delete.go
│   │   ├── group.go
│   │   └── tui.go
│   ├── task/               # Shared task models
│   │   └── task.go
│   ├── ui/                 # Bubble Tea TUI components and styling
│   │   ├── model.go
│   │   ├── update.go
│   │   └── view.go
│   └── web/                # Embedded web UI (htmx templates, PWA manifest, service worker, icons)
│       ├── web.go
│       ├── templates/
│       └── static/
├── docs/screenshots/       # README screenshots
├── go.mod
└── README.md
```

## 🛠️ Prerequisites

- **Go 1.27+** (the version declared by `go.mod`).

## 🚀 Getting started

### 1. Clone and install dependencies

```bash
# Clone repository
git clone https://github.com/bobellobo/todo-go-app.git
cd todo-go-app

# Download dependencies
go mod download
```

## 🌐 Deploying the API server

The server is a standalone Go process backed by SQLite. It listens on port `8081`
and creates `app.db` in its current working directory. Keep that file on persistent
storage and back it up; it contains all tasks.

### Run locally

Start the server from the repository root:

```bash
go run ./cmd/server
```

The API is then available at `http://localhost:8081`.

### Build and run on a Linux server

Install Go on the server, clone the repository, and build the server binary:

```bash
git clone https://github.com/bobellobo/todo-go-app.git
cd todo-go-app
go mod download
go build -o todo-server ./cmd/server
./todo-server
```

For a persistent deployment, create a dedicated service account and run the binary
with a service manager such as `systemd`. Example service file:

```ini
# /etc/systemd/system/todo-server.service
[Unit]
Description=Todo REST API
After=network.target

[Service]
User=todo
Group=todo
WorkingDirectory=/opt/todo-go-app
ExecStart=/opt/todo-go-app/todo-server
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Install and start the service:

```bash
sudo useradd --system --home /opt/todo-go-app --shell /usr/sbin/nologin todo
sudo chown -R todo:todo /opt/todo-go-app
sudo systemctl daemon-reload
sudo systemctl enable --now todo-server
sudo systemctl status todo-server
```

The server binds to `127.0.0.1:8081` by default, so only the local machine can
reach it. Set `TODO_LISTEN_ADDR` to change it, for example
`TODO_LISTEN_ADDR=0.0.0.0:8081` to listen on every interface. For public access, put it behind a
reverse proxy with HTTPS and expose only the proxy port (normally `443`).
Do not expose the SQLite database file or run the process as `root`. Configure
firewall rules so port `8081` is reachable only from the reverse proxy or trusted
clients. The server requires a bearer token in the `Authorization` header.

### Configure API authentication

Generate a long random token on the server and keep it out of the repository:

```bash
openssl rand -hex 32
```

Set the resulting value as `TODO_API_TOKEN` in the server's environment. The
server refuses to start if this variable is missing:

```bash
export TODO_API_TOKEN="replace-with-a-long-random-token"
./todo-server
```

For the `systemd` deployment above, add an environment file readable only by
the service account:

```bash
sudo install -o todo -g todo -m 600 /dev/null /opt/todo-go-app/server.env
sudo sh -c 'printf "TODO_API_TOKEN=%s\n" "replace-with-a-long-random-token" > /opt/todo-go-app/server.env'
```

Add this line to the `[Service]` section:

```ini
EnvironmentFile=/opt/todo-go-app/server.env
```

Then restart the service:

```bash
sudo systemctl daemon-reload
sudo systemctl restart todo-server
```

The token is validated by the Go server using a constant-time comparison.
Requests without the exact header receive `401 Unauthorized`:

```bash
curl -H "Authorization: Bearer replace-with-a-long-random-token" \
  http://127.0.0.1:8081/tasks
```

### Caddy reverse proxy

Caddy terminates HTTPS and forwards the `Authorization` header to the Go
server. A minimal Caddyfile is:

```caddyfile
api.example.com {
    reverse_proxy 127.0.0.1:8081
}
```

Keep port `8081` closed to the public internet and allow it only from the
local machine or the private network. The Go server remains responsible for
checking the token, so authentication cannot be bypassed by connecting
directly to the backend. Do not put the token in the Caddyfile or in a
publicly tracked configuration file.

Verify the deployment from the server or a trusted client:

```bash
curl -H "Authorization: Bearer replace-with-a-long-random-token" \
  http://127.0.0.1:8081/tasks
curl -H "Authorization: Bearer replace-with-a-long-random-token" \
  http://127.0.0.1:8081/groups
```

## 🌍 Web UI

The server also serves the web interface at `/` (e.g. `https://api.example.com/`).
The page itself is public, but every task request it makes goes through the same
bearer-token check as the API.

On first visit, paste the value of `TODO_API_TOKEN` into the **connect to your task
server** box. The token is stored in the browser's `localStorage` and only sent with
task requests:

<p>
  <img src="docs/screenshots/web-connect-token.png" alt="Web UI asking for the server access token" width="700">
</p>

Add a task with an optional group:

<p>
  <img src="docs/screenshots/web-add-task.png" alt="Web UI add-task form with a task title and the work group" width="700">
</p>

Use the **group** selector to filter the list, click the checkbox to toggle a task,
and **Delete** to remove it:

<p>
  <img src="docs/screenshots/web-filtered-tasks.png" alt="Web UI task list filtered on the work group" width="700">
</p>

The site ships a web manifest and a service worker, so it can be installed as an
app from the browser menu ("Install app" / "Add to Home screen"). Installation
requires HTTPS, which the Caddy setup above provides.

## 🖥️ Build and use the CLI (`taskctl`)

Build the CLI from the repository root:

```bash
go build -o taskctl ./cmd/taskctl
```

On Windows, build `taskctl.exe` instead:

```powershell
go build -o taskctl.exe ./cmd/taskctl
```

The CLI uses `http://localhost:8081` by default. For a remote server, configure
the base URL with the `TASKCTL_API_URL` environment variable and the bearer
token with `TASKCTL_API_TOKEN`. Set them once per
terminal session:

**PowerShell:**

```powershell
$env:TASKCTL_API_URL = "https://api.example.com"
$env:TASKCTL_API_TOKEN = "replace-with-a-long-random-token"
.\taskctl.exe list
```

**Command Prompt:**

```cmd
set TASKCTL_API_URL=https://api.example.com
set TASKCTL_API_TOKEN=replace-with-a-long-random-token
taskctl.exe list
```

**Linux/macOS:**

```bash
export TASKCTL_API_URL="https://api.example.com"
export TASKCTL_API_TOKEN="replace-with-a-long-random-token"
./taskctl list
```

To persist the value, add the corresponding `export` command to your shell
profile, or set a Windows user environment variable and open a new terminal:

```powershell
[Environment]::SetEnvironmentVariable(
  "TASKCTL_API_URL",
  "https://api.example.com",
  "User"
)
[Environment]::SetEnvironmentVariable(
  "TASKCTL_API_TOKEN",
  "replace-with-a-long-random-token",
  "User"
)
```

For a one-time override, use the `--url` flag. The flag takes precedence over
the environment variable:

```bash
./taskctl --url https://api.example.com list
```

The URL should contain only the scheme and host (and, if needed, a path prefix);
do not add `/tasks` or `/groups`, because the CLI appends those paths.
The CLI and TUI attach `Authorization: Bearer <TASKCTL_API_TOKEN>` to every
API request. Never commit the token, print it in logs, or paste it into a
public issue or shell history.

### CLI Commands

| Action | Command example |
| ----------- | ----------- |
| List all tasks | `./taskctl list` |
| List tasks in group | `./taskctl list group-name` |
| Add a new task | `./taskctl add "Buy groceries" -g personal` |
| Toggle task status | `./taskctl done 1`  ***(1 being the task ID)*** |
| Delete a task | `./taskctl delete 1` ***(Triggers dynamic remapping)*** |
| List active groups | `./taskctl group list` |
| List group tasks | `./taskctl group tasks devops` |
| Launch TUI | `./taskctl tui` |

## 🎨 Interactive TUI
The TUI uses the same API URL configuration as the CLI. After setting
`TASKCTL_API_URL`, launch the full-screen terminal interface:

```bash
./taskctl tui
```

### Keyboard shortcuts in TUI

- `j` / `k` or `↑` / `↓`: Navigate tasks up/down
- `Space` or `Enter`: Toggle task completion status (`[ ]` ↔ `[✓]`)
- `a` or `n`: Add a new task (supports typing `-g groupname`) 
- `g`: Open interactive Group Filter Submenu 
- `d` or Backspace: Delete task 
- `r`: Refresh tasks from API 
- `q`: Exit TUI

### TUI preview

Task list across all groups:

<p>
  <img src="docs/screenshots/tui-all-tasks.png" alt="taskctl TUI listing all tasks with their groups" width="800">
</p>

Adding a task inline with `a`, using `-g` to set its group:

<p>
  <img src="docs/screenshots/tui-new-task.png" alt="taskctl TUI new-task input with a -g devops group flag" width="600">
</p>

Group filter menu opened with `g`:

<p>
  <img src="docs/screenshots/tui-select-filter-group.png" alt="taskctl TUI group filter menu" width="600">
</p>

## REST API Reference

| Method | Route | Description |
| ----------- | ----------- | ----------- |
| `GET` | `/tasks` | List all tasks (Supports query param `?group=name`) |
| `POST` | `/tasks` | Create a new task |
| `PATCH` | `/tasks/{id}/toggle` | Toggle task completion status |
| `DELETE` | `/tasks/{id}` | Delete task by ID and re-index remaining IDs |
| `GET` | `/groups` | Retrieve active groups and task counts |

All routes above require `Authorization: Bearer <TODO_API_TOKEN>`. The web UI uses
an equivalent set of routes under `/web/` (`/web/todos`, `/web/groups`) that return
HTML fragments for htmx instead of JSON; they are protected by the same token.


```bash
# Example curl request
curl -X POST http://localhost:8081/tasks \
  -H "Authorization: Bearer replace-with-a-long-random-token" \
  -H "Content-Type: application/json" \
  -d '{"title":"Configure firewall", "group":"devops"}'
```
