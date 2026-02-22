# GitOps Case Study - CI/CD Pipeline with GitHub Actions & ArgoCD

Kubernetes üzerinde GitOps yaklaşımıyla CI/CD pipeline kurulumu.

## Mimari
```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Git Push    │────►│GitHub Actions│────►│   Registry   │────►│   ArgoCD     │
│  (Kod)       │     │ (CI/Build)   │     │  (Image)     │     │  (CD/Deploy) │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                            │                                          │
                     Self-hosted Runner                                │
                     (Autoscale 1-4)                                   │
                            │                                          │
                            └──────────────────────────────────────────┘
                                               │
                                               ▼
                                      ┌──────────────┐
                                      │  Kubernetes  │
                                      │  (hello-app) │
                                      └──────────────┘
```

## Kullanılan Teknolojiler

| Bileşen | Teknoloji | Amaç |
|---------|-----------|------|
| VM | Vagrant + VirtualBox | Local Kubernetes ortamı |
| Provisioning | Ansible | Otomatik kurulum |
| Kubernetes | Minikube | Local K8s cluster |
| Image Registry | Docker Registry | Container image depolama |
| CI | GitHub Actions | Build otomasyonu |
| Runner | Actions Runner Controller | Self-hosted runner (K8s içinde) |
| Build Tool | Kaniko | Docker daemon'sız image build |
| CD | ArgoCD | GitOps deployment |
| Package Manager | Helm | Kubernetes paket yönetimi |

## Proje Yapısı
```
c4n-gitops-case-study/
├── Vagrantfile                    # VM tanımı (8GB RAM, 4 CPU)
├── playbook.yml                   # Ansible kurulum playbook
├── registry-deployment.yaml       # Docker Registry kurulumu
├── argocd-values.yaml            # ArgoCD Helm konfigürasyonu
├── argocd-app.yaml               # ArgoCD Application tanımı
├── runner-rbac.yaml              # Runner Kubernetes yetkileri
├── runner-deployment.yaml        # Self-hosted runner tanımı
├── runner-autoscaler.yaml        # Runner autoscale (1-4)
├── registry-cleanup-cronjob.yaml # 60 gün retention policy
└── README.md
```

## Kurulum

### 1. VM Başlat
```bash
vagrant up
vagrant ssh
```

### 2. Minikube Kontrol
```bash
minikube status
kubectl get nodes
```

### 3. Bileşenleri Kontrol Et
```bash
# Registry
kubectl get pods -n registry

# ArgoCD
kubectl get pods -n argocd

# Runner
kubectl get pods -n actions-runner-system

# Uygulama
kubectl get pods -n hello-app
```

## Erişim

### SSH Tunnel (Mac'ten)
```bash
# ArgoCD UI
ssh -L 8080:192.168.49.2:30080 vagrant@192.168.56.40

# Hello App
ssh -L 9090:192.168.49.2:30090 vagrant@192.168.56.40
```

### URL'ler

| Servis | URL | Credentials |
|--------|-----|-------------|
| ArgoCD | http://localhost:8080 | admin / (kubectl ile al) |
| Hello App | http://localhost:9090 | - |
| Registry | http://192.168.49.2:30500 | - |

### ArgoCD Şifre Alma
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

## CI/CD Akışı

### 1. Kod Değişikliği (CI)
```bash
# hello-app/main.go değiştir
git add .
git commit -m "Update app"
git push
```

- GitHub Actions tetiklenir
- Self-hosted runner işi alır
- Kaniko image build eder
- Registry'ye push eder

### 2. Deployment (CD)
```bash
# my-app/values.yaml'daki tag'i güncelle
image:
  tag: ""

git add .
git commit -m "Update image tag"
git push
```

- ArgoCD değişikliği algılar
- Otomatik sync başlar
- Yeni pod'lar oluşur

## Bileşen Detayları

### Docker Registry
```yaml
# registry-deployment.yaml
- Port: 30500
- Storage: 5Gi PVC
- Delete enabled: true (retention için)
```

### GitHub Actions Runner
```yaml
# runner-autoscaler.yaml
- Min replicas: 1
- Max replicas: 4
- Scale up threshold: 75% busy
- Scale down threshold: 25% busy
```

### ArgoCD Application
```yaml
# argocd-app.yaml
- Source: GitHub repo (my-app/ klasörü)
- Destination: hello-app namespace
- Sync: Automated + Self-heal
```

### 60 Gün Retention
```yaml
# registry-cleanup-cronjob.yaml
- Schedule: Her gün 02:00
- Action: 60 günden eski image'ları sil
```

## Komutlar

### Registry
```bash
# Image listele
curl http://$(minikube ip):30500/v2/_catalog

# Tag listele
curl http://$(minikube ip):30500/v2/hello-app/tags/list
```

### ArgoCD
```bash
# Application durumu
kubectl get applications -n argocd

# Manuel sync
kubectl -n argocd patch application hello-app --type merge -p '{"operation": {"sync": {}}}'
```

### Runner
```bash
# Runner durumu
kubectl get runnerdeployment -n actions-runner-system
kubectl get horizontalrunnerautoscaler -n actions-runner-system
```

## Öğrenilen Kavramlar

| Kavram | Açıklama |
|--------|----------|
| GitOps | Git = Source of Truth, declarative deployment |
| CI/CD | Continuous Integration / Continuous Deployment |
| Self-hosted Runner | GitHub Actions'ı kendi altyapında çalıştırma |
| Kaniko | Docker daemon olmadan container build |
| ArgoCD | Kubernetes GitOps controller |
| RBAC | Role-Based Access Control |
| HPA | Horizontal Pod Autoscaler |
