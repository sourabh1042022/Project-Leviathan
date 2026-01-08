## Adversary Simulation
Security controls were validated using deception-based adversary emulation. A honeytoken HTTP service exposing sensitive endpoints was deployed within the cluster.

An internal attacker pod simulated compromised workload behavior by issuing unauthorized requests. All access attempts were logged with full context, validating detection coverage and telemetry fidelity.
