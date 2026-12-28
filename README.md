# k8s-purple-defense-lab

Single-node **K3s** hardening and defense lab running bare-metal on an HP Pavilion 23 All-in-One (`kali-purple-sentinel`, Kali GNU/Linux Rolling, 3.4 GiB RAM). Focused on container security posture, resource-constrained tuning, and realistic incident documentation alongside active local telemetry services.

## Control-Plane Tuning (`/etc/rancher/k3s/config.yaml`)

Disabled non-essential add-ons to protect host RAM alongside local SOC/observability daemons (`grafana-server`, `loki`, `wazuh-dashboard`, `alloy`):
- `traefik`
- `local-storage`
- `metrics-server`
- Bound control plane locally (`127.0.0.1`)

## Hardened Workload (`manifests/secure-pod.yaml`)

`secure-sentinel-pod` runs `nginx:alpine` with:
- Non-root execution (`runAsNonRoot: true`, `runAsUser: 10001`, `fsGroup: 10001`)
- Dropped capabilities (`drop: ["ALL"]`) and `allowPrivilegeEscalation: false`
- `readOnlyRootFilesystem: true` paired with writable `emptyDir` mounts (`/var/cache/nginx`, `/run`, `/tmp`)

### MITRE ATT&CK Container Hardening Alignment

- **Escape to Host (`T1611`) & Exploitation for Privilege Escalation (`T1068`):** Mitigated by dropping all Linux capabilities (`drop: ["ALL"]`), setting `allowPrivilegeEscalation: false`, and enforcing non-root UID/GID `10001`.
- **Impair Defenses (`T1562`) & Masquerading / Binary Modification (`T1036`):** Mitigated by `readOnlyRootFilesystem: true`, blocking attackers from modifying container binaries or dropping persistent tools outside scoped `emptyDir` scratch mounts (`/var/cache/nginx`, `/run`, `/tmp`).
- **Valid Accounts / Cloud & Container Administration API (`T1078` / `T1651`):** Attack surface reduced on the control plane by binding K3s locally (`127.0.0.1`) and removing unused cluster add-ons.

## NIST CSF Mapping (Detect, Respond, Recover)

| NIST CSF Function | Lab Activity & Artifact | Verification / Evidence |
| :--- | :--- | :--- |
| **Detect** | Readiness probes (`503` on `:8181/ready`), `kubectl describe` events, and `journalctl -u k3s` tracking `kine` Slow SQL (`1.8s`–`2.7s`), housekeeping stalls, and `remotedialer` retries. | `screenshots/coredns-status.txt`, `screenshots/pods-all.txt` |
| **Respond** | Pod recreation (`coredns-577d995dff-h6pzc`), manifest validation (`kubectl apply --dry-run=client`), and pausing `k3s` (`sudo systemctl stop k3s`) to contain host I/O and RAM contention. | `screenshots/kubectl_status_and_ram_status.png` |
| **Recover** | Rebuilding `manifests/secure-pod.yaml` with `emptyDir` mounts for `/var/cache/nginx`, `/run`, and `/tmp`, verifying `0` restarts on `secure-sentinel-pod`, and isolating CoreDNS re-tests in low-load windows. | `manifests/secure-pod.yaml`, `screenshots/nodes.txt` |

## Troubleshooting & Verified Findings

- **YAML indentation & paste corruption:** Rebuilt `manifests/secure-pod.yaml` cleanly via `printf` and validated before applying.
- **Read-only root filesystem writes:** Caught `nginx:alpine` failing on `/var/cache/nginx/client_temp` before mounting `emptyDir` volumes; pod reached `Running` with `0` restarts.
- **Final CoreDNS `0/1` readiness & contention finding:** Even after deleting and recreating CoreDNS (`coredns-577d995dff-h6pzc`, IP `10.42.0.240`, `EndpointSlice` present), the pod stayed `0/1` after 21+ minutes with `503` readiness failures (`Plugins not ready: "kubernetes"`), and `nslookup kubernetes.default` from `secure-sentinel-pod` timed out. Underlying `k3s` journal logs showed `kine` SQLite `Slow SQL` queries (`1.8s`–`2.7s`), `kubelet` housekeeping stalls, and `remotedialer` reconnect retries against `192.168.1.157:6443` while all four telemetry services remained active on 3.4 GiB RAM.

## Session Workflow

- **Re-test window:** Stop `grafana-server`, `loki`, `wazuh-dashboard`, and `alloy` before starting `k3s` if you want to isolate whether CoreDNS reaches `1/1` without background I/O pressure.
- **Pause after capture:** Run `sudo systemctl stop k3s` to return memory to the host once checks finish.

## Evidence

- `screenshots/kubectl_status_and_ram_status.png` — `kubectl describe` volume/event tail and `free -h` memory snapshot
- `screenshots/pods-all.txt` / `screenshots/nodes.txt` — CLI state exports
- `screenshots/coredns-status.txt` — Final CoreDNS `0/1` readiness timeout export (when saved)
