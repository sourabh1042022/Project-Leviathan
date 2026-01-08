## Disaster Recovery
Due to single-VM constraints, traditional high-availability and regional failover are not implemented.

Recovery is achieved through VM-level snapshots combined with Git-based state reconciliation via Argo CD. This ensures deterministic restoration of platform state while explicitly acknowledging the absence of RTO/RPO guarantees.
