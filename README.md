# 🛡️ Kubernetes Security Hardening Project

## 🚀 Project Overview
This project demonstrates **defense-in-depth** Kubernetes security by enforcing **Zero-Trust** networking, **policy-as-code** admission control, **runtime threat detection**, and **least-privilege** access on a production-style GKE cluster.

## 🏗️ Security Architecture
```text
Developer → GitHub → CI (Trivy)
                  ↓
             Hardened GKE Cluster
       ┌───────────┼───────────┐
     OPA       NetworkPolicy    RBAC
  (Admission)     (Zero Trust) (Least Privilege)
       ↓
     Falco (Runtime Detection)
```

## 🛠️ Tech Stack & Tools
* **Infrastructure:** GKE (Google Kubernetes Engine)
* **Supply Chain Security:** Trivy (Image Vulnerability Scanning)
* **Policy as Code:** OPA Gatekeeper (Admission Controllers)
* **Runtime Security:** Falco (Behavioral Threat Detection)
* **Network Security:** Kubernetes Network Policies (Zero-Trust/Default Deny)

## 📂 Project Structure
* `/k8s`: Core deployment manifests.
* `/reports`: Audit logs and security scan results (Trivy, Falco logs).
* `/images`: Proof-of-Concept screenshots showing security controls in action.

## 🔒 Key Implementations

### 1. Network Segmentation
Implemented a **Default Deny** firewall policy. Traffic is explicitly allowed only between the Frontend and Backend API.
* *Proof:* See `images/k8s-network-segmentation-test.png`

### 2. Runtime Threat Detection
Deployed **Falco** with custom rules to detect sensitive file access (e.g., `/etc/shadow`).
* *Evidence:* See `falco-alerts.txt` for captured intrusion attempts.

### 3. Least Privilege RBAC
Audited and remediated overprivileged Service Accounts, moving from `ClusterAdmin` to scoped permissions.
* *Proof:* See `rbac-audit.yaml` and `images/rbac-least-privilege-proof.png`

### 4. Policy Enforcement (OPA)
Configured Gatekeeper to block privileged containers and enforce resource limits.

## 📜 How to Reproduce
1.  Provision GKE cluster.
2.  Apply policies from `default-deny.yaml` and `allow-api-traffic.yaml`.
3.  Install Falco via Helm and apply `custom-falco-rules.yaml`.
4.  Run validation tests using the `hacker-pod`.
