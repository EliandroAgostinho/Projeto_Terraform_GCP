# 🚀 Projeto Terraform GCP — Infraestrutura Elástica e Automatizada

> Laboratório: **Automatizando a implantação da infraestrutura usando Terraform**  
> Plataforma: **Google Cloud Skills Boost / Coursera**

Este repositório contém um projeto Terraform que provisiona, de forma automática, recursos na **Google Cloud Platform (GCP)**, focado em **escalabilidade, automação e boas práticas de Infraestrutura como Código (IaC)**.

---

## 🌐 O que este projeto cria na Cloud

Com um único `terraform apply`, são criados:

- **VPC Network**
  - Rede `mynetwork` em modo auto
- **Firewall Rules**
  - ICMP (ping)
  - SSH (porta 22)
  - RDP (porta 3389)
  - HTTP (porta 80)
- **Compute Engine Instance**
  - VM Debian
  - IP externo
  - Interface de rede ligada à VPC

---

⚙️ Pré‑requisitos
Conta Google Cloud

Cloud Shell ou Terraform instalado localmente

Permissões para criar:

VPC

Firewall rules

Compute Engine instances

🛠️ Como executar
1️⃣ Inicializar o Terraform
terraform init

2️⃣ Validar a configuração
terraform validate

3️⃣ Ver o plano
terraform plan

4️⃣ Criar a infraestrutura
terraform apply

5️⃣ Destruir a infraestrutura
terraform destroy

📡 Testes de funcionamento
Após o apply, podes validar:

✔️ VPC criada
Console GCP → VPC Network → Networks

✔️ Regras de firewall
Console GCP → VPC Network → Firewall

✔️ VM criada
Console GCP → Compute Engine → VM Instances

✔️ Ping na VM (SSH)  
ping -c 4 8.8.8.8

🧩 Conceitos trabalhados
Infraestrutura como Código (IaC)

Provider Google Cloud

Criação de VPC e firewall via código

Provisionamento de VM Compute Engine

Boas práticas de versionamento:

.terraform/ ignorado

terraform.tfstate ignorado

Repositório limpo e leve

🎓 Contexto do laboratório
Este projeto faz parte do curso:

Elastic Google Cloud Infrastructure: Scaling and Automation  
Módulo: Automatizando a implantação da infraestrutura usando Terraform

👤 Autor
Eliandro Agostinho  
Terraform • Google Cloud • DevOps • IaC

## 📁 Estrutura do repositório

```bash
Projeto_Terraform_GCP/
│
├── Instância/           # Módulo/parte da configuração da VM
│   ├── main.tf
│   ├── variables.tf
│   └── provider.tf
│
├── mynetwork.tf         # Definição da VPC e regras de firewall
├── provider.tf          # Configuração do provider Google
└── .gitignore           # Exclusão de .terraform e terraform.tfstate
