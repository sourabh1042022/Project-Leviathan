# Project Leviathan – Deployment & Validation Guide
**Autonomous, Threat-Informed Zero Trust Defense Ecosystem**

---

## Architecture Overview

Project Leviathan is deployed as a **single-VM, multi-node Kubernetes environment** using **kind**, with **GitOps (Argo CD)** as the enforcement layer. Zero Trust controls are applied across:

- **Network isolation** (Cilium eBPF microsegmentation)
- **Service-to-service authentication** (Istio mTLS STRICT)
- **Supply-chain controls** (Kyverno admission + Cosign verification)
- **Runtime detection** (Falco)
- **Deception-based validation** (honeytoken endpoints + attacker simulation)

This guide documents **how the platform was deployed, enforced, and validated** in a constrained environment.

> **Scope:** architecture correctness, security enforcement, validation evidence  
> **Out of scope:** enterprise HA control plane, regional failover DR, managed cloud services

---

## 1️⃣ Environment Topology

### Host / VM Baseline

| Item | Value |
|---|---|
| Execution model | Single VM (local) |
| Kubernetes distribution | `kind` (Docker-based) |
| Node layout | 1 control-plane + 2 workers |
| Primary constraint | Zero-cost + memory ceiling |
| Operating model | Staged sync-waves to avoid OOM |

### Kubernetes Cluster Nodes

| Node | Role |
|---|---|
| `leviathan-control-plane` | Control plane |
| `leviathan-worker` | Worker |
| `leviathan-worker2` | Worker |

---

## 2️⃣ Prerequisites

### Required Tools

- Docker (engine running)
- kubectl
- kind
- helm
- istioctl (for Istio install)
- git

### Minimum Resources (Single VM)

- Recommended VM RAM: **12–16 GB**
- CPU: **4+ vCPU**
- Disk: **40+ GB**

> The platform is designed to run **in waves** due to memory limitations; not all components are intended to run simultaneously at full scale.

---

## 3️⃣ Cluster Deployment (kind)

### A. Create kind cluster

If your repo contains a cluster config (example path shown), deploy with:

```bash
kind create cluster --name leviathan --config implementation/kind-cluster/config.yaml
kubectl get nodes -o wide
```

If no config is used, a default cluster can be created:

```bash
kind create cluster --name leviathan
kubectl get nodes
```

### B. Verify node readiness

```bash
kubectl get nodes
kubectl -n kube-system get pods
```

Expected:
- All nodes in `Ready`
- Core system pods running without crash loops

---

## 4️⃣ GitOps Deployment (Argo CD)

Argo CD is the control plane for **desired state**, drift correction, and staged orchestration.

### A. Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait until the core pods are running:

```bash
kubectl -n argocd get pods
```

### B. Access Argo CD

Port-forward:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Get admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

Login (CLI optional):

```bash
argocd login localhost:8080 --username admin --password <PASSWORD> --insecure
```

### C. App-of-apps & Sync-Waves

Leviathan uses staged deployment to prevent OOM. Sync-waves ensure the platform installs in a stable sequence such as:

- Wave 0: Argo baseline + namespaces
- Wave 1: Network / platform (Cilium)
- Wave 2: Security enforcement (Kyverno, Falco)
- Wave 3: Service identity (Istio)
- Wave 4: Deception + validation workloads
- Wave 5: Intelligence / automation stack (as capacity allows)

> Sync-wave sequencing is essential in a single-VM environment.

---

## 5️⃣ Network Microsegmentation (Cilium)

Cilium is used as the CNI and policy enforcement engine.

### A. Install Cilium (Helm)

```bash
helm repo add cilium https://helm.cilium.io
helm repo update
helm install cilium cilium/cilium --namespace kube-system
```

Verify:

```bash
kubectl -n kube-system get pods -l k8s-app=cilium
kubectl -n kube-system get ds cilium
```

### B. Policy Model (Default-deny + allowlists)

Recommended approach:

1. Apply **namespace default-deny**
2. Add **explicit allow rules** for required flows only

Example (conceptual) default deny policy:

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: default-deny
  namespace: <namespace>
spec:
  endpointSelector: {}
  ingress: []
  egress: []
```

### C. Validate microsegmentation

Create a test pod and attempt cross-namespace access without allowlists (should fail):

```bash
kubectl run test-a --image=alpine -n <ns-a> -- sleep 3600
kubectl run test-b --image=alpine -n <ns-b> -- sleep 3600
kubectl -n <ns-a> exec -it test-a -- sh
# inside pod:
apk add --no-cache curl
curl http://<service-in-ns-b>
```

Expected:
- Denied until allow policy is added

---

## 6️⃣ Service Identity (Istio mTLS STRICT)

Istio enforces mutual TLS between services to prevent unauthorized service impersonation and ensure encrypted service-to-service traffic.

### A. Install Istio

```bash
istioctl install --set profile=demo -y
kubectl get pods -n istio-system
```

### B. Enable sidecar injection for target namespaces

```bash
kubectl label namespace <namespace> istio-injection=enabled --overwrite
```

### C. Enforce STRICT mTLS

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: <namespace>
spec:
  mtls:
    mode: STRICT
```

Apply:

```bash
kubectl apply -f implementation/network-security/istio-mtls/peerauth-strict.yaml
```

### D. Validate mTLS enforcement

- Validate that plaintext traffic is blocked (where applicable)
- Validate services communicate correctly after sidecars + STRICT policy

---

## 7️⃣ Supply Chain Enforcement (Kyverno + Cosign)

### A. Install Kyverno

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
helm install kyverno kyverno/kyverno -n kyverno --create-namespace
kubectl -n kyverno get pods
```

### B. Cosign keypair and signing flow (example)

Install Cosign (Linux):

```bash
curl -sSL https://raw.githubusercontent.com/sigstore/cosign/main/install.sh | sh
sudo mv cosign /usr/local/bin/
cosign version
```

Generate keys:

```bash
cosign generate-key-pair
ls -l cosign.key cosign.pub
```

Sign an image:

```bash
cosign sign --key cosign.key docker.io/<your-username>/<image>:<tag>
```

Verify:

```bash
cosign verify --key cosign.pub docker.io/<your-username>/<image>:<tag>
```

### C. Create Cosign public key secret (required for admission verification)

If your Kyverno verify policy references a secret (common approach), create it:

```bash
kubectl -n kyverno create secret generic cosign-pub --from-file=cosign.pub
kubectl -n kyverno get secret cosign-pub
```

> In Leviathan validation, an intentional failure case was observed: when `cosign-pub` is missing, Kyverno blocks admission. This is expected and proves enforcement.

### D. Apply Kyverno verify policy (conceptual)

Your repo may contain Kyverno policies under:

- `implementation/supply-chain/kyverno-policies/`

Apply:

```bash
kubectl apply -f implementation/supply-chain/kyverno-policies/
```

### E. Validate enforcement

Attempt to deploy an unsigned image (should be blocked), then deploy a signed image (should pass).

---

## 8️⃣ Runtime Detection (Falco)

### A. Install Falco

```bash
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update
helm install falco falcosecurity/falco -n falco --create-namespace
kubectl -n falco get pods
```

### B. Validate Falco alerts

Common validation actions:

- exec into a container
- unexpected shell spawn
- privileged escalation attempts (where permitted)

Example:

```bash
kubectl run demo --image=nginx -n <namespace>
kubectl -n <namespace> exec -it demo -- sh
```

Expected:
- Falco generates an alert for shell access inside container (depending on ruleset)

---

## 9️⃣ Deception & Adversary Simulation (Honeytokens)

Leviathan validates controls using deception endpoints and internal attacker simulation.

### A. Deploy honeytoken service

Expected location (per repo structure):
- `implementation/deception/` (or similar)

Apply (example):

```bash
kubectl apply -f implementation/deception/
kubectl -n deception get pods,svc
```

Honeytoken endpoints (example):
- `/`
- `/admin`
- `/sensitive-data`

### B. Simulate internal attacker pod

```bash
kubectl run attacker --image=alpine -n deception -- sleep 3600
kubectl -n deception exec -it attacker -- sh
apk add --no-cache curl
curl -i http://<honeytoken-service>/admin
curl -i http://<honeytoken-service>/sensitive-data
```

### C. Validate detection outcome

Expected validation outcome:
- Unauthorized access attempts are logged with:
  - endpoint path
  - timestamp
  - source pod/IP (where captured)
  - request metadata (where implemented)

This is how Leviathan proves “Zero Trust” is not just policy but **validated detection capability**.

---

## 🔟 Intelligence & Automation Layer (Staged)

Depending on memory budget, Leviathan stages heavier components in later waves.

Common components referenced in the project deliverables:
- Kafka (event streaming)
- Neo4j (graph/intel store)
- Vault (secrets)
- n8n (SOAR automation)

Recommended staged deployment approach:

1. Keep platform + security layers stable
2. Scale down demo apps (if required)
3. Deploy intelligence stack for timed validation windows

> In single-VM mode, do not attempt to run all heavy services concurrently unless you have sufficient headroom.

---

## 1️⃣1️⃣ Resource Governance & Operating Waves

### A. Why waves exist
The project explicitly operates under memory constraints. Waves ensure stable deployment without OOM or cascading failure.

### B. Practical wave plan (recommended)
- **Wave 1:** kind + Argo + Cilium
- **Wave 2:** Kyverno + Falco (policy + runtime)
- **Wave 3:** Istio STRICT mTLS (service identity)
- **Wave 4:** Honeytokens + attacker simulation (validation)
- **Wave 5:** Kafka/Neo4j/Vault/n8n (time-window demos)

---

## 1️⃣2️⃣ Disaster Recovery (Snapshot + Git Reconciliation)

### Implemented DR Model
- VM-level snapshot recovery
- Git as the authoritative state
- Argo CD resync to restore desired state

### Explicitly not implemented
- Multi-node HA control plane
- Regional failover
- Automated RTO/RPO guarantees

This is documented intentionally to avoid false resilience claims.

---

## 1️⃣3️⃣ Validation Checklist (What to Verify)

| Capability | Validation Method | Expected Result |
|---|---|---|
| GitOps enforcement | Argo sync status | Synced/Healthy apps |
| Microsegmentation | Default-deny test | Blocked traffic until allowlist |
| mTLS STRICT | PeerAuthentication STRICT | Encrypted authenticated svc traffic |
| Signed-image enforcement | Kyverno verify | Unsigned blocked, signed allowed |
| Runtime detection | Falco exec test | Alert generated |
| Deception validation | Attacker pod to honeytoken endpoints | Access logged and flagged |
| DR restore | Snapshot + Argo resync | Platform recovers deterministically |

---

## 1️⃣4️⃣ Expected Outcome

- End-to-end Zero Trust enforcement under real constraints
- Policy-as-code security controls enforced at runtime and admission time
- Measurable validation via adversary simulation
- Documented trade-offs and enterprise scaling path

Project Leviathan demonstrates that **security correctness is independent of scale**, and can be validated through disciplined architecture, enforcement, and evidence.

---

## Repository Reference Map

- `architecture/` → architecture diagrams
- `docs/` → narrative documentation (executive summary, design, controls, DR, trade-offs)
- `implementation/` → manifests, cluster config, deployment assets
- `evidence/` → screenshots, validation results, proof artifacts
