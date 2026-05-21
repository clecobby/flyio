# Fly.io Multi-Framework Deploy

Three apps — Phoenix, Node.js, Python — each exposing GET endpoints that return machine info as raw HTML.

## Apps

| Framework | App Name | URL |
|-----------|----------|-----|
| Phoenix (Elixir) | `179030-phoenix` | https://179030-phoenix.fly.dev |
| Node.js (Express) | `179030-node` | https://179030-node.fly.dev |
| Python (FastAPI) | `179030-python` | https://179030-python.fly.dev |

---

## Endpoints

Each app exposes three GET routes:

| Route | Response |
|-------|----------|
| `/` | `<dl>` with machine info |
| `/hello` | `<dl>` with machine info |
| `/hello/:name` | `<dl>` with machine info |

### Response format

```html
<dl>
  <dt>Machine ID</dt>
  <dd><!-- FLY_MACHINE_ID --></dd>

  <dt>Machine Name</dt>
  <dd><!-- FLY_APP_NAME --></dd>

  <dt>Image</dt>
  <dd><!-- FLY_IMAGE_REF --></dd>

  <dt>Created At</dt>
  <dd><!-- fetched from Machines API --></dd>

  <dt>Region</dt>
  <dd><!-- FLY_REGION --></dd>

  <dt>Private IP</dt>
  <dd><!-- FLY_PRIVATE_IP --></dd>

  <dt>State</dt>
  <dd><!-- "started" --></dd>
</dl>
```

---

## How machine data is sourced

| Field | Source |
|-------|--------|
| Machine ID | `FLY_MACHINE_ID` (auto-injected by Fly) |
| Machine Name | `FLY_APP_NAME` (auto-injected by Fly) |
| Image | `FLY_IMAGE_REF` (auto-injected by Fly) |
| Region | `FLY_REGION` (auto-injected by Fly) |
| Private IP | `FLY_PRIVATE_IP` (auto-injected by Fly) |
| State | hardcoded `"started"` — app is serving the request |
| Created At | `GET http://_api.internal:4280/v1/apps/{app}/machines/{id}` — requires `FLY_API_TOKEN` |

`created_at` is the only field that requires an API call. All others come free from Fly's injected environment.

---

## Required secret

```sh
fly secrets set FLY_API_TOKEN=<your-token> --app 179030-phoenix
fly secrets set FLY_API_TOKEN=<your-token> --app 179030-node
fly secrets set FLY_API_TOKEN=<your-token> --app 179030-python
```

The API call hits Fly's **internal** hostname (`_api.internal:4280`) — no public internet request.

---

## Project structure

```
flyio/
├── elixir_phoenix_app/
│   ├── Dockerfile
│   ├── fly.toml
│   ├── mix.exs
│   └── lib/
│       ├── elixir_phoenix_app/
│       │   ├── application.ex
│       │   └── services/machine_service.ex
│       └── elixir_phoenix_app_web/
│           ├── router.ex
│           └── controllers/hello_controller.ex
│
├── nodejs_app/
│   ├── Dockerfile
│   ├── fly.toml
│   ├── package.json
│   └── src/
│       ├── index.js
│       ├── controllers/helloController.js
│       ├── routes/helloRoutes.js
│       └── services/machineService.js
│
└── python_app/
    ├── Dockerfile
    ├── fly.toml
    ├── main.py
    ├── requirements.txt
    └── app/
        ├── controllers/hello_controller.py
        ├── services/machine_service.py
        └── routes/__init__.py
```

---

## Deploy

```sh
cd elixir_phoenix_app && fly deploy
cd ../nodejs_app      && fly deploy
cd ../python_app      && fly deploy
```

---

## Docker (local)

```sh
# Phoenix
docker build -t 179030-phoenix ./elixir_phoenix_app
docker run -p 4000:4000 179030-phoenix

# Node
docker build -t 179030-node ./nodejs_app
docker run -p 3000:3000 179030-node

# Python
docker build -t 179030-python ./python_app
docker run -p 8000:8000 179030-python
```
