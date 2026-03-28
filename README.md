# 🛡️ Kubernetes Security Hardening Project

## 🚀 Project Overview
This project demonstrates **defense-in-depth** Kubernetes security by enforcing **Zero-Trust** networking, **policy-as-code** admission control, **runtime threat detection**, and **least-privilege** access on a production-style GKE cluster.

## 🏗️ Security Architecture
```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#E1F5FE', 'edgeLabelBackground':'#ffffff', 'tertiaryColor': '#fff'}}}%%
flowchart TD
    %% Define Nodes %%
    Dev[Developer]
    Repo(GitHub Repository)

    subgraph CI [1. Supply Chain Security CI]
        direction TB
        GHA[GitHub Actions]
        Trivy[Trivy: Image Vulnerability Scanner]
        ECR(Secure GCR/GAR Registry)
    end

    subgraph GKE [Hardened GKE Cluster]
        direction TB
        K8sAPI[Kubernetes API Server]

        subgraph Admission [2. Admission Control Bouncer]
            OPA[OPA Gatekeeper: Policy Enforcement]
        end

        subgraph RuntimeNet [3. Zero-Trust Networking]
            direction LR
            NP[NetworkPolicy: Default Deny]
            Front[Frontend Pod]
            Back[Backend Pod]
        
        end

        subgraph RuntimeThreat [4. Runtime Threat Detection]
            Falco[Falco: Behavioral CCTV]
            Alerts[[Critical Security Alerts]]
        end
    end

    %% Define Connections %%
    Dev -->|Push Code| Repo
    Repo -->|Trigger| GHA
    GHA -->|Build & Scan| Trivy
    Trivy -->|Clean Image Pushed| ECR
    
    GHA -->|kubectl apply secure manifests| K8API
    K8sAPI -->|Validate Request| OPA
    OPA -->|Allowed| K8sAPI

    %% Inside Cluster Flows %%
    K8sAPI -->|Schedule Pods| RuntimeNet
    
    Front -.->|Blocked by Default| NP
    Back -.->|Blocked by Default| NP
    Front ===>|Explicitly Allowed Traffic| Back

    Falco ===>|Detects Malicious Activity e.g., /etc/shadow access| Alerts

    %% Styling for Security Elements %%
    classDef security fill:#FFCDD2,stroke:#C62828,stroke-width:2px,rx:10,ry:10;
    class Trivy,OPA,NP,Falco,Alerts security;
    
    classDef cloud fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,rx:10,ry:10;
    class ECR,GKE cloud;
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
