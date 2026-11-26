# ⚙️ Automação e Hardening de Servidores Linux com Ansible

Laboratório prático de **Gerenciamento de Configuração** e **Infraestrutura como Código (IaC)** utilizando **Ansible** para automatizar o provisionamento, segurança básica (*hardening*) e deploy de um servidor web **Nginx** em sistemas Linux (Ubuntu).

---

### 🎯 Objetivo do Projeto

Demonstrar na prática a aplicação de **idempotência** na administração de servidores Linux, eliminando configurações manuais propensas a falhas e padronizando ambientes através de Playbooks, Handlers e Templates Jinja2.

---

### 🛠️ O que o Playbook Automatiza

1. **Gerenciamento de Pacotes:** Atualiza o repositório `apt` e instala utilitários essenciais de diagnóstico (`curl`, `htop`, `net-tools`, `vim`), firewall (`ufw`) e o servidor `nginx`.
2. **Gestão de Usuários:** Cria o usuário operacional `devops-admin` com privilégios administrativos (`sudo`).
3. **Hardening de Segurança:** Desabilita o acesso direto via `root` no daemon SSH (`/etc/ssh/sshd_config`).
4. **Firewall (UFW):** Libera apenas as portas necessárias para operação (`22/TCP` e `80/TCP`).
5. **Deploy Dinâmico (Jinja2):** Renderiza uma página HTML customizada coletando automaticamente os fatos (*Ansible Facts*) do servidor alvo (Hostname, Versão do SO, Arquitetura e IP).
6. **Handlers:** Reinicia os serviços (`nginx` e `ssh`) apenas quando houver alteração real nos arquivos de configuração.

---

### 🚀 Como Testar Localmente (Ambiente de Lab com Docker)

O repositório inclui um ambiente isolado em Docker para simular um servidor Ubuntu remoto sem precisar criar VMs na nuvem.

#### Pré-requisitos
* **Ansible** e **sshpass** instalados no host controlador (`sudo apt install -y ansible sshpass`)
* **Docker & Docker Compose**

#### Passo a Passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   cd ansible-linux-server-automation
   ```

2. **Suba o servidor alvo simulado:**
   ```bash
   docker compose -f lab-env/docker-compose.yml up -d --build
   ```

3. **Teste a conectividade do Ansible com o alvo:**
   ```bash
   ansible all -m ping
   ```

4. **Execute o Playbook de provisionamento:**
   ```bash
   ansible-playbook playbooks/setup-webserver.yml
   ```

5. **Valide o resultado no navegador:**
   Acesse `http://localhost:8088` para visualizar a página gerada dinamicamente com os dados do servidor.

6. **Encerrar o laboratório:**
   ```bash
   docker compose -f lab-env/docker-compose.yml down
   ```
