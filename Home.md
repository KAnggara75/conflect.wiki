# Conflect

**Conflect (Config Reflect)** is a high-performance distributed configuration server for managing application configurations across multiple environments and Git branches, inspired by Spring Cloud Config.

---

## Features

- 🔄 **Git-based Configuration**: Store configurations in Git repositories with branch support
- 🌍 **Multi-Environment**: Support for multiple environments (`dev`, `staging`, `production`, etc.)
- 📁 **Multiple Formats**: Support for YAML (`.yaml`, `.yml`), JSON (`.json`), and Properties (`.properties`) files
- 🔐 **Authentication**: Bearer token authentication and HMAC-SHA256 webhook signature verification
- ⚡ **Rate Limiting**: Built-in in-memory sliding window rate limiting
- 🔔 **Webhook & Periodic Pull**: Automatic configuration updates via Git webhooks and optional periodic pull
- 📊 **Metrics**: Prometheus metrics exposed at `/metrics`
- 🚀 **High Performance**: Non-blocking asynchronous worker queue and concurrent request handling

---

## Installation

```bash
go get github.com/KAnggara75/conflect
```

Or build from source:

```bash
git clone https://github.com/KAnggara75/conflect.git
cd conflect
go build -ldflags="-s -w" -o conflect cmd/conflect/conflect.go
```

---

## Configuration

Conflect is configured using environment variables:

| Variable          | Description                      | Default               |
| ----------------- | -------------------------------- | --------------------- |
| `APP_PORT`        | HTTP server port                 | `8080`                |
| `RATE_LIMIT`      | Rate limit (requests per minute) | `10`                  |
| `REPO_PATH`       | Local path for git repository    | `./etc/conflect/repo` |
| `REPO_URL`        | Git repository URL               | -                     |
| `DEFAULT_BRANCH`  | Default git branch               | `main`                |
| `APP_AUTH_SECRET` | Authentication token             | -                     |
| `GIT_AUTH_TOKEN`  | Git authentication token         | -                     |

### File-based Secrets

For containerized/Kubernetes deployments, you can mount secrets as files:

- `APP_AUTH_SECRET_FILE`: Path to file containing auth secret
- `GIT_AUTH_TOKEN_FILE`: Path to file containing git token
- `REPO_URL_FILE`: Path to file containing repository URL

---

## Usage

### Starting the Server

```bash
export REPO_URL="https://github.com/your-org/config-repo"
export GIT_AUTH_TOKEN="your-github-token"
export APP_AUTH_SECRET="your-secret-token"

go run cmd/conflect/conflect.go
```

### API Endpoints

#### Health Check
```http
GET /health
```

#### Get Configuration
```http
GET /{application}/{environment}/{label?}
Authorization: Bearer <APP_AUTH_SECRET>
```

Example:
```http
GET /myapp/production/main
```

Response:
```json
{
  "name": "myapp",
  "profiles": ["production"],
  "label": "main",
  "version": "abc123...",
  "propertySources": [
    {
      "name": "myapp-production.yaml",
      "source": {
        "server.port": 8080,
        "database.host": "localhost"
      }
    }
  ]
}
```

#### Webhook (Automatic Updates)
```http
POST /webhook
X-Hub-Signature-256: sha256=<hmac-sha256-signature>
Content-Type: application/json

{
  "ref": "refs/heads/main",
  "after": "<commit-sha>"
}
```

---

## Configuration File Priority

Conflect loads and merges configuration files in the following order (highest to lowest priority):

1. `{application}-{environment}.{ext}` (e.g., `myapp-production.yaml`)
2. `application-{environment}.{ext}` (e.g., `application-production.yaml`)
3. `application.{ext}` (e.g., `application.yaml`)

Supported file extensions: `.yaml`, `.yml`, `.json`, `.properties`.

---

## Monitoring

Conflect exposes Prometheus metrics at `/metrics`:

- HTTP request duration & count by endpoint
- Webhook signature verification failures
- Rate limit hits
- Configuration load times

---

## Running Tests

```bash
# Run all tests
go test ./...

# Run tests with coverage
go test ./... -coverprofile=coverage.out
go tool cover -func=coverage.out
```

---

## License

Licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](https://github.com/KAnggara75/conflect/blob/main/LICENSE) for details.
