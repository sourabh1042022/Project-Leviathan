## Architecture Design
The platform is built on a Kubernetes control plane using a local kind cluster composed of one control-plane node and two worker nodes. All infrastructure and security state is declaratively managed through Git and continuously reconciled using Argo CD.

Key architectural principles include:
- Git as the single source of truth
- Default-deny networking
- Explicit trust boundaries
- Deterministic recovery via code

Service deployment is orchestrated using sync-wave sequencing to prevent resource exhaustion under memory constraints.
