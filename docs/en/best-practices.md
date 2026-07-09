# Best Practices

## Operations

- Prefer small, reversible changes.
- Keep an active rollback path for service and network changes.
- Record commands used during incidents.
- Automate repeated procedures after the second or third repetition.
- Use version control for scripts, documentation, and infrastructure definitions.

## Security

- Use least privilege for users, services, containers, and CI jobs.
- Patch systems on a schedule that matches exposure and business risk.
- Disable unused services.
- Treat secrets as managed assets with owners, rotation, and audit trails.
- Review firewall rules and public listeners regularly.

## Documentation

- Document intent, not just commands.
- Include prerequisites, expected output, and rollback steps in runbooks.
- Keep examples copyable, but explain the assumptions behind them.
- Mark destructive commands clearly.

## Performance

- Measure before tuning.
- Compare against a baseline.
- Change one variable at a time.
- Keep performance notes with workload context.
