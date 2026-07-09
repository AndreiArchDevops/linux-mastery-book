# 10. Automatizacion y CI

La automatizacion convierte procedimientos manuales en flujos repetibles y revisables. Una buena automatizacion tiene entradas claras, salida predecible, logs utiles y fallos seguros.

```mermaid
flowchart LR
  Commit[Commit] --> CI[GitHub Actions]
  CI --> Lint[Lint]
  CI --> Test[Pruebas]
  CI --> Build[Construccion]
  Build --> Revision[Revision]
```

## GitHub Actions para MkDocs

```yaml
name: docs
on:
  pull_request:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: mkdocs build --strict
```

## Lista para scripts

- Validar argumentos.
- Usar `set -euo pipefail` cuando corresponda.
- Citar variables.
- Registrar que cambio.
- Hacer explicitas las operaciones destructivas.
- Mantener secretos fuera de logs.

!!! tip "Buena practica"
    Trata CI como un revisor constante que detecta formato, enlaces rotos, pruebas fallidas y empaquetado inseguro.

!!! warning "Nota de seguridad"
    Los pull requests de forks pueden ejecutar codigo no confiable. No expongas credenciales de despliegue a esos flujos.

## Ejercicio

Agrega un job de CI que ejecute `shellcheck` sobre scripts en `scripts/`.

## Laboratorio: Simulacion local de CI

```bash
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
mkdocs build --strict
```
