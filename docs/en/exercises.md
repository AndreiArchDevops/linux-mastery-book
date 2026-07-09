# Exercises

## Fundamentals

1. Explain the difference between the kernel, a distribution, and a shell.
2. Find three commands installed under `/usr/bin` and identify their packages.
3. Use `man` to find one option of `find` that you did not know.

## Storage

1. Compare `df -h` and `du -sh`.
2. Create a directory that only your user can read.
3. Explain why `/proc` does not consume normal disk space.

## Networking

1. Identify your default route.
2. Find all listening TCP sockets.
3. Explain the difference between `127.0.0.1` and `0.0.0.0`.

## Bash

1. Write a script that exits with code `2` when arguments are missing.
2. Convert a loop into a function.
3. Explain why `"$@"` is usually safer than `$*`.

## Containers

1. Build a container that runs as a non-root user.
2. Compare `docker run --rm` with a named container.
3. Explain one risk of mounting `/var/run/docker.sock` into a container.
