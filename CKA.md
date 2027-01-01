# 🎯 CKA Plan — 25 Dec 2025 → 5 Jan 2026

**Exam aim:** **~5–10 Jan 2026** — plan still targets **5 Jan**; use **6–10 Jan** as buffer if needed  
**Status:** CKAD **98/100**; CKA course completed through **Cluster Maintenance**; next video = **Security – Section Introduction**  
**Target:** **~75+**
**Strategy:** Skip CKAD-overlap theory → do CKA-specific labs fast → Security + Storage + Networking + Cluster Maintenance + Troubleshooting → Mocks/Killer.sh → weak-area review.  
**Assumption:** 6–8 focused hours/day. If you only have 4h/day, cut Helm/Kustomize/CRD/Operator videos first — never cut Troubleshooting/Security/Networking labs.

> **Note:** Plan starts **25 Dec**. If you have 20–30 min on 24 Dec, only do a pre-flight: verify `etcdctl snapshot save/restore` and `kubeadm upgrade plan/apply` commands. Otherwise fold this into the morning of 25 Dec.

---

## 📅 Daily Plan

| Date | Focus | Must-Do Actions | Done When |
|---|---|---|---|
| **Thu 25 Dec** | 🔐 **Security Part 1 — CKA-specific** | 20-min pre-flight: verify **etcd backup/restore + kubeadm upgrade** commands. Then: Security intro → TLS basics → TLS in Kubernetes → Certificate Creation → View Certificates → Certificates API → KubeConfig + labs. | You can inspect certs with `openssl`, create/approve CSR, and use kubeconfig contexts. |
| **Fri 26 Dec** | 🔐 **Security Part 2 + finish Security** | RBAC → ClusterRoles → ServiceAccounts → Image Security → SecurityContexts → NetworkPolicy labs. Skim CRD/Controllers/Operator unless current CKA blueprint requires. Do **all Security labs**. | RBAC/SA/NetworkPolicy labs done; weak spots noted. |
| **Sat 27 Dec** | 💾 **Storage — complete section** | Docker storage → CSI → Volumes → PV/PVC → PVC in Pods → StorageClass + labs. CKAD overlap: focus on **CSI expansion, StorageClass, access modes, reclaim policy**. | Storage labs done; can create PV/PVC/StorageClass from YAML quickly. |
| **Sun 28 Dec** | 🌐 **Networking Part 1 — CKA-specific** | Networking intro → switching/routing/gateways/CNI → DNS → CoreDNS → Network Namespaces → Docker networking/CNI → Cluster Networking → Pod Networking → CNI in K8s → ipam weave + labs. Watch prereq videos at **1.25–1.5x**. | CNI/pod networking labs done; understand CNI config path. |
| **Mon 29 Dec** | 🌐 **Networking Part 2 — Services/DNS/Ingress/Gateway** | Service Networking → DNS in K8s → CoreDNS → Ingress → Ingress annotations/rewrite → Gateway API + labs. CKAD overlap: do labs only; focus on **Service networking/CoreDNS/Ingress/Gateway**. | Service/DNS/Ingress labs done. |
| **Tue 30 Dec** | 🏗️ **Cluster Design + kubeadm Install/Upgrade** | Design cluster → infra choice → HA → ETCD in HA → kubeadm deployment + labs. Review **kubeadm upgrade plan/apply**, control-plane/worker upgrade, drain/uncordon, etcd backup/restore. | Can explain HA/etcd; kubeadm upgrade/backup commands memorized. |
| **Wed 31 Dec** | 📦 **Helm + Kustomize — skim/labs only** | Helm intro/install/components/charts/basics/customize/lifecycle + labs. Kustomize: kustomization.yaml, transformers, patches, overlays + labs. Do **basic labs only**; don’t deep-dive unless weak. | Helm deploy/upgrade lab + Kustomize overlay lab done. |
| **Thu 1 Jan** | 🛠️ **Troubleshooting Part 1 — highest priority** | Application Failure → Control Plane Failure → Worker Node Failure + labs/solutions. Use `kubectl logs`, `describe`, `get events`, `crictl`, `journalctl`, static pod manifests. | You can diagnose app/control-plane/worker failures without solution. |
| **Fri 2 Jan** | 🛠️ **Troubleshooting Part 2 + JSONPath + Lightning Lab** | Network Troubleshooting + lab. JSONPath in Kubernetes + labs Q1–Q8. Lightning Lab 1 all questions. Practice `kubectl get ... -o jsonpath`, `custom-columns`, `sort-by`. | Network troubleshooting lab + JSONPath labs + Lightning Lab 1 done. |
| **Sat 3 Jan** | ⚡ **Mumshad Mock 1 + Killer.sh Session 1** | Morning: **Mumshad Mock Exam 1** timed + review. Afternoon: **Killer.sh CKA Session 1** timed + full review. Record top 5 weak areas. If energy is low, do Mock 1 + review only and move Killer.sh 1 to Jan 4 morning — **never skip review**. | Mock 1 + Killer.sh 1 reviewed; weak-area list written. |
| **Sun 4 Jan** | 🏁 **Mock 2 + targeted weak areas + exam logistics** | Morning: **Mumshad Mock Exam 2** timed + review. Afternoon: redo failed labs from Security/Troubleshooting/Networking/Storage; **Killer.sh Session 2 optional/review**; `kubectl explain`; official docs navigation; PSI check; command sheet. **No new topics after this day.** | Mock 2 reviewed; top weak areas closed; exam environment checked. |
| **Mon 5 Jan** | 🏆 **CKA Exam** | 20-min command sheet review only: etcd backup/restore, kubeadm upgrade, cert checks, RBAC, NetworkPolicy, Ingress, PV/PVC, JSONPath. No new labs. | Exam done. |

---

## 🧪 Practice & Mock Exam Room

| Source | When | Use |
|---|---|---|
| **Mumshad Mock Exams 1–2** | Jan 3, Jan 4 | Timed, then full review |
| **Mumshad Mock Exam 3** | Optional only if ahead | Do not sacrifice review time |
| **Killer.sh CKA Session 1** | Jan 3 | Harder than exam; learn from solutions |
| **Killer.sh CKA Session 2** | Jan 4 optional/review | Use for weak-area review if time |
| **KodeKloud CKA mocks / Killercoda CKA scenarios** | Jan 2–4 | Targeted weak-area practice |
| **Official Kubernetes docs + `kubectl explain`** | Daily | Exam-speed reference practice |
| **Mumshad Lightning Labs** | Jan 2 | Speed and command fluency |

> **Killer.sh rule:** Don’t panic if first score is low. Killer.sh is intentionally harder. Target **60%+ first pass**, then review to **85%+ understanding**.

---

## ✅ Readiness Target

- **Mumshad mocks:** **85–90+**
- **Killer.sh:** **60–70+ first pass is acceptable**, but every mistake reviewed
- **Weak-area retries:** **all failed labs redone**
- **Exam target:** **~75+**

## 🚫 Stop Rules

1. **Don’t rewatch CKAD-overlap videos deeply** — Pods, Deployments, Services basics, ConfigMaps/Secrets, Jobs, Ingress basics, PV/PVC basics, NetworkPolicy basics.
2. **Do labs first, videos second** for familiar topics.
3. **If behind by 1 day:** cut Helm/Kustomize/CRD/Operator videos; keep Security, Networking, Troubleshooting, kubeadm/etcd, mocks.
4. **Jan 4 = no new topics.** Only review, mocks, weak areas, and exam logistics.

## 🔑 Must-Memorize Command Areas

- `etcdctl snapshot save/restore`
- `kubeadm upgrade plan/apply`, drain/uncordon
- `openssl x509`, CSR create/approve
- `kubectl auth can-i`, Role/RoleBinding/ClusterRole
- NetworkPolicy + Ingress YAML patterns
- PV/PVC/StorageClass YAML
- `kubectl get -o jsonpath`, `custom-columns`, `sort-by`
- `kubectl logs/describe/events`, `crictl`, `journalctl` for troubleshooting

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
NOTES
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

*Pause container:* A tiny container that starts first in every Pod and holds the Pod's network/IPC namespaces, so app containers share networking and can restart without losing the Pod's IP/identity.

kubectl configuration could be found in `/var/lib/kubelet/config.yaml` Or `ps aux | grep kubelet`

#TODO: learn custom-columns command. Super helpful & easy!

#Note: manual scheduling bypasses taints & tolerations, ex: (setting `nodeName` as controller plane would schedule it regardless if there was a taint)

> https://www.udemy.com/course/certified-kubernetes-administrator-with-practice-tests/learn/lecture/14295628 # Before exam: double check scheduling phases and extention possabilities

> https://www.udemy.com/course/certified-kubernetes-administrator-with-practice-tests/learn/lecture/48755033#overview
`kubeadm join` command for manual Horizonal scaling
`Cluster AutoScaler` obj for automated Scaling

# TODO: practice cluster upgrading & etcd backup

# Tip: when resorting etcd, make sure to use --data-dir to forward new store to a new dir (ex: etcd-from-backup). Afterwards, change only the volume path in etcd.yaml (no need to change volumeMount & --data-dir in commands)

# Note: For Kubernetes CSR spec.request, encode as a single line: `base64 -w 0 akshay.csr` (-w 0 disables line wrapping on GNU base64; tr -d "\n" is the portable alternative.)

# Reminder:
> alias k=kubectl # defines alias/shortcut for kubectl command
> export KUBECONFIG=/path # defines an envVar that's avaliable for current shell only / temp
> echo 'export KUBECONFIG=/path/to/kubeconfig' >> ~/.bashrc # defines an envVar that's avaliable for new shells / Persistent

### Linux Networking Commands

| Command | Purpose |
|---|---|
| `ip link` | Show network interfaces |
| `ip addr` | Show IP addresses |
| `ip addr add IP/24 dev eth0` | Assign IP (`dev` = interface, `/24` = subnet prefix) |
| `ip route` | Show routing table |
| `ip route add NETWORK via GATEWAY` | Add route (`via` = gateway) |
| `arp` | Show IP-to-MAC mappings |
| `netstat -plnt` | Show listening TCP ports (`-p` = process, `-l` = listening, `-n` = numeric, `-t` = TCP) |
| `route` | Show/manage routing table (legacy) |

### crictl vs systemctl

**Why needed?** Useful for CKA troubleshooting when Kubernetes components or nodes are not working as expected. `crictl` inspects containers, while `systemctl` and `journalctl` help troubleshoot system services.

| Tool | Command | Purpose |
|---|---|---|
| **crictl** | `crictl ps` | List running containers |
| | `crictl pods` | List Pod sandboxes |
| | `crictl images` | List images |
| | `crictl logs <id>` | View container logs |
| **systemctl** | `systemctl status kubelet` | Check service status |
| | `systemctl restart kubelet` | Restart service |
| | `systemctl stop kubelet` | Stop service |
| **journalctl** | `journalctl -u kubelet` | View service logs |
| | `journalctl -u kubelet -f` | Follow service logs |

**Remember:**
- `crictl` → Inspect containers.
- `systemctl` → Manage system services.
- `journalctl` → View system service logs.


# **Troubleshooting reminder:** If a certificate file (`.crt`) exists on the control-plane node but the component reports it missing, check the Pod's `volumeMounts` and corresponding `volumes` configuration. The file may not be mounted into the container.

