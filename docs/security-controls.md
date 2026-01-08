## Security Controls
### Network Security
Cilium is used as the Container Network Interface, enforcing eBPF-based microsegmentation with namespace-level default-deny policies and explicit allowlists.

### Service Authentication
Istio enforces STRICT mutual TLS between services, ensuring encrypted and authenticated service-to-service communication.

### Supply Chain Security
Kyverno admission policies enforce signed-image verification using Cosign. Unsigned or unverifiable workloads are blocked at deployment time.

### Runtime Detection
Falco monitors runtime behavior and system calls to detect anomalous or policy-violating activity.
