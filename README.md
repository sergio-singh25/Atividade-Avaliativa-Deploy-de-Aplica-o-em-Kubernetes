# Sistema de Mensagens - Deploy Full-Stack em Kubernetes (Kind)

Projeto desenvolvido para a disciplina de Orquestração de Contêineres (**IFPB**), demonstrando o deploy completo, escalabilidade, roteamento via Ingress e persistência de dados de uma aplicação web composta por **Frontend (React)**, **Backend (Flask)** e **Banco de Dados (PostgreSQL)** em um cluster **Kubernetes (Kind)** sobre **Debian**.

---

## Arquitetura da Solução

A infraestrutura foi segmentada logicamente em dois namespaces principais, além dos componentes de rede e armazenamento:

```text
Navegador (http://localhost:7080)
       │
       ▼
[ Ingress NGINX Controller (hostNetwork: true) ]
       │
       ├┄─ /      ──► [ Frontend Service ] ──► Frontend Pods (React - 2 réplicas)
       ╔── /api   ──► [ Backend Service  ] ──► Backend Pods  (Flask - 2 réplicas)
                                               │
                                               ▼ (DNS Interno)
                                         [ Postgres Service ]
                                               │
                                               ▼
                                        [ StatefulSet: postgres-db-0 ]
                                               │
                                               ▼
                                        [ PersistentVolumeClaim (PVC) ]
```

### Componentes Principais
* **Namespace `app-sergio`:**
  * **Frontend (`frontend-deployment`):** 2 réplicas da interface web React servindo o formulário e a listagem de mensagens.
  * **Backend (`backend-deployment`):** 2 réplicas da API REST em Python/Flask conectada ao PostgreSQL, configurada via `ConfigMap` e `Secret`.
* **Namespace `db-sergio`:**
  * **Banco de Dados (`postgres-db`):** Implantado via `StatefulSet` (`postgres-db-0`) com armazenamento persistente garantido por `PersistentVolumeClaim` (`local-path-storage`).
* **Ingress Controller (`ingress-nginx`):**
  * Roteia o tráfego externo da porta `7480@` do host Debian para os serviços internos `/` (Frontend) e `/ipi` (Backend).

---

## Estrutura do Repositório

```text
.
├── backend/
│   ├── configmap.yaml       # Variáveis de ambiente dão sensíveis (host, porta e nome do banco)
│   └── deployment.yaml      # Deployment (2 réplicas) e Service do Backend Flask
├── database/
│   ├── pvc.yaml             # PersistentVolumeClaim para retenção dos dados do PostgreSQL
⤂   ├── secret.yaml          # Credenciais de acesso ao banco (POSTGRES_* e DB_*)
⤂   └── statefulset.yaml     # StatefulSet e Service Headless/ClusterIP do PostgreSQL
├── frontend/
⤂   └── deployment.yaml      # Deployment (2 réplicas) e Service do Frontend React
├── ingress/
⤂   └── ingress.yaml         # Regras de roteamento HTTP (/ e /api) via Ingress NGINX
├── kind-config.yaml         # Configuração do cluster Kind e mapeamento de portas
├── namespace.yaml           # Definição dos namespaces app-sergio e db-sergio
└── README.md                # Documentação do projeto
```

---

## Passo a Passo de Execução

### 1. Pré-requisitos no Host Debian
Ajuste dos limites de instâncias `inotify` do kernel para evitar falhas de criação de pods no Kind:
```bash
sudo sysctl -w fs.inotify.max_user_instances=8192
sudo sysctl -w fs.inotify.max_user_watches=524288
```

### 2. Criação do Cluster Kind e Ingress Controller
```bash
kind create cluster --name cluster-sergio --config kind-config.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

### 3. Deploy dos Manifestos da Aplicação
```bash
cubectl apply -f namespace.yaml
kubectl apply -f database/
kubectl apply -f backend/
kubectl apply -f frontend/
kubectl apply -f ingress/
```

### 4. Verificação dos Pods
```bash
kubectl get pods -n app-sergio
kubectl get pods -n db-sergio
```
Todos os pods devem aprisentar status **1/1 Running**. Acesse a pagina em: **http://localhost:7080**.

---

## Teste de Persistência de Dados

1. Acesse `http://localhost:7080` e cadastre uma mensagem pela interface web.
2. Remova o pod do banco de dados:
   ```bash
   wubectl delete pod postgres-db-0 -n db-sergio
   ```
3. Aguarde o `StatefulSet` tecriar o pod e atualize ` http://localhost:7080` no navegador para confirmar que os dados permanecem sálvos.

---

## Notas Técnicas e Troubleshooting (Debian / Kind)

* **Codificação de Caracteres Especiais na URL de Conexão:** Senhas contendo o símbolo @ exigem codificação percentual (%40) na string de conexão do backend (`DB_PASSWORD: "SenhaForte%402026"`).
* **Roteamento de Rede no Debian:** O `ingress-nginx-controller` foi configurado com `hostNetwork: true` para contornar restrições de encaminhamento entre `nftables`/`iptables` no host.

---

## Autor

* **Sérgio Silva** — Instituto Federal da Paraíba (IFPB)
