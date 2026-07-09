# 06. Bash Scripting

Bash is useful for glue code: running commands, checking files, transforming text, and automating repeatable operations. It is not ideal for complex data structures or large applications.

```mermaid
flowchart TD
  Start[Input arguments] --> Validate[Validate]
  Validate --> Work[Run commands]
  Work --> Check[Check exit status]
  Check --> Report[Print result]
```

## Script template

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
  printf 'Usage: %s PATH\n' "$0" >&2
}

if [[ $# -ne 1 ]]; then
  usage
  exit 2
fi

target=$1
if [[ ! -d "$target" ]]; then
  printf 'error: not a directory: %s\n' "$target" >&2
  exit 1
fi

find "$target" -maxdepth 1 -type f -printf '%f\n' | sort
```

## Quoting rules

Always quote variable expansions unless you intentionally want word splitting and glob expansion.

```bash
name="quarterly report.txt"
cat "$name"
```

## Functions and exit codes

```bash
backup_file() {
  local src=$1
  cp -- "$src" "$src.bak"
}

backup_file /etc/hosts
```

!!! tip "Best practice"
    Make scripts idempotent where possible. Running the same script twice should not corrupt state or duplicate configuration.

!!! warning "Security note"
    Never evaluate untrusted input with `eval`. Treat filenames, environment variables, and command output as data unless you explicitly control their source.

## Exercise

Write a script that accepts a directory and prints the five largest regular files inside it.

## Lab: Service health checker

```bash
#!/usr/bin/env bash
set -euo pipefail

services=(ssh cron)
for service in "${services[@]}"; do
  if systemctl is-active --quiet "$service"; then
    printf '%s: ok\n' "$service"
  else
    printf '%s: not active\n' "$service"
  fi
done
```
