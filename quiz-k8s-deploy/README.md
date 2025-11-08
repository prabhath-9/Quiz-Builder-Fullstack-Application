# Quiz Builder Kubernetes + Ansible Deployment

## Structure
```
quiz-k8s-deploy/
 ├─ app/
 │   ├─ frontend/ (Vite React)
 │   └─ backend/  (Spring Boot)
 ├─ inventories/
 │   └─ prod/
 │       ├─ hosts
 │       └─ group_vars/
 │           └─ all.yml
 ├─ playbooks/
 │   └─ deploy.yml
 ├─ roles/
 │   ├─ build_and_push/
 │   │   └─ tasks/main.yml
 │   └─ k8s_deploy/
 │       ├─ tasks/main.yml
 │       └─ templates/*.yaml.j2
 ├─ ansible.cfg
```

## Prereqs
- Docker installed & logged in (`docker login`)
- Kubernetes cluster kubeconfig at `~/.kube/config`
- Ansible & collections:
```powershell
ansible-galaxy collection install kubernetes.core community.docker
```

## Variables (`inventories/prod/group_vars/all.yml`)
Edit image registry user, DB creds, ingress host, etc.

## Build & Deploy (Ansible)
```powershell
ansible-playbook playbooks/deploy.yml
```
Override image tag:
```powershell
ansible-playbook playbooks/deploy.yml -e images.tag=v1.0.1
```

## Manual Docker Test
```powershell
docker build -t yourusername/quizbuilder-frontend:v1.0.0 ./app/frontend
docker build -t yourusername/quizbuilder-backend:v1.0.0 ./app/backend
docker push yourusername/quizbuilder-frontend:v1.0.0
docker push yourusername/quizbuilder-backend:v1.0.0
```

## Verify
```powershell
kubectl get pods -n quiz-builder
kubectl get svc -n quiz-builder
kubectl get ingress -n quiz-builder
```
If Minikube:
```powershell
minikube service list
```
Visit: `http://quizbuilder.local/`

## Scaling
```powershell
kubectl scale deployment backend --replicas=5 -n quiz-builder
kubectl get hpa -n quiz-builder
```
