# 🔒 Laboratório Prático de UFW (Uncomplicated Firewall)

Este repositório contém o ambiente de laboratório e os scripts de provisionamento para o artigo: **"Para além do iptables: um guia prático de segurança para sysadmins emocionados. Parte: 1 - UFW"**.

O objetivo é fornecer um ambiente Ubuntu 22.04 limpo e seguro, provisionado com [Vagrant](https://www.vagrantup.com/), para que você possa testar e aprender com segurança os comandos do UFW sem o risco de se trancar fora do seu próprio servidor (ou WSL).

---

## 🚀 Como Executar este Laboratório

Para rodar este ambiente de testes em sua máquina local, siga os passos abaixo.

### Pré-requisitos

Antes de começar, você precisará ter as seguintes ferramentas instaladas:

* [Git](https://git-scm.com/downloads)
* [Vagrant](https://www.vagrantup.com/downloads)
* Um provedor de virtualização:
    * [Hyper-V](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v) (Recomendado no artigo, se você usa Windows Pro)
    * [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (Uma alternativa multi-plataforma)

### Passos para o GitHub (e sua máquina local)

1.  **Clone o Repositório**
    Abra seu terminal e clone este projeto:
    ```bash
    git clone [https://github.com/seu-usuario/seu-repositorio-ufw-lab.git](https://github.com/seu-usuario/seu-repositorio-ufw-lab.git)
    cd seu-repositorio-ufw-lab
    ```

2.  **Suba a VM com Vagrant**
    O `Vagrantfile` neste repositório está configurado para usar o Hyper-V.

    * **Para usuários Hyper-V** (Execute o Powershell como Administrador):
        ```powershell
        vagrant up --provider=hyperv
        ```
    * **Para usuários VirtualBox**:
        Basta comentar a linha `config.vm.provider "hyperv"` no `Vagrantfile` e rodar:
        ```bash
        vagrant up
        ```

3.  **Acesse a VM**
    Após o provisionamento ser concluído (o UFW já estará instalado e ativado), acesse a máquina virtual via SSH:
    ```bash
    vagrant ssh
    ```

A VM já está configurada com as políticas padrão de segurança (`deny incoming`, `allow outgoing`) e com a porta SSH (`22/tcp`) liberada para que você pudesse acessá-la.

Você está pronto para começar o laboratório!

---

## 🧪 O que está Provisionado?

O `Vagrantfile` automatiza toda a configuração inicial para você. Ele executa o `provision.sh` (baseado no script *inline* do artigo) que faz o seguinte:

1.  Atualiza os pacotes (`apt-get update`).
2.  Instala o UFW (`apt-get install ufw -y`).
3.  **Define as Políticas Padrão:**
    * `ufw default deny incoming` (Bloqueia todas as conexões de entrada).
    * `ufw default allow outgoing` (Permite todas as conexões de saída).
4.  **Libera o Acesso SSH:**
    * `ufw allow ssh` (Regra crucial para não perdermos o acesso).
5.  **Ativa o Firewall:**
    * `ufw --force enable`

---

## 📚 Comandos do Laboratório (Guia Rápido)

Com o ambiente pronto, aqui estão os principais comandos do artigo para você testar dentro da VM (`vagrant ssh`).

### 1. Status e Perfis

```bash
# Verificar os perfis de aplicação conhecidos
sudo ufw app list

# Ver o status do firewall com regras numeradas
sudo ufw status numbered
```

### 2. Regras Básicas (Permitir, Negar, Rejeitar)

```bash
# Permitir tráfego HTTPS (porta)
sudo ufw allow 443/tcp

# Permitir um intervalo de portas (ex: FTP passivo)
sudo ufw allow 30000:31000/tcp

# Negar um IP (DROP silencioso)
sudo ufw deny from 10.0.2.15

# Rejeitar uma porta (Responde com 'port-unreachable')
sudo ufw reject 80/tcp
```

### 3. Proteção contra Força Bruta (Rate Limiting)

```bash
# Limita conexões SSH (6 conexões por IP nos últimos 30s)
sudo ufw limit ssh
```

### 4. Regras por Origem e Destino

```bash
# Permitir tudo de uma sub-rede específica
sudo ufw allow from 10.0.2.0/24

# Permitir que um IP acesse um serviço (ex: MySQL)
sudo ufw allow from 10.0.2.10 to any port 3306 proto tcp

# Permitir um serviço UDP (ex: NTP)
sudo ufw allow 123/udp

# Permitir um serviço que usa TCP e UDP (ex: DNS)
sudo ufw allow port 53 proto any
```

### 5. Perfis de Aplicação Customizados

```bash
# Crie seu perfil
cat << EOF | sudo tee /etc/ufw/applications.d/meu-app-go > /dev/null
[Meu App Go]
title=Serviço customizado em Go
description=Servidor web de alta performance
ports=8080,8081/tcp|9100/tcp
EOF

# Libere o perfil
sudo ufw allow 'Meu App Go'

# Libere o perfil apenas para uma rede
sudo ufw allow from 10.0.2.0/24 to any app 'Meu App Go'
```

### 6. Gerenciamento e "Botão do Pânico"

```bash
# Deletar uma regra pelo número
sudo ufw delete 2

# Inserir uma regra em uma posição específica
sudo ufw insert 2 allow from 198.51.100.5 to any app 'Meu App Go'

# Ativar logs (nível 'low' por padrão)
sudo ufw logging on
# (Verifique os logs em /var/log/ufw.log)

# Desabilitar o firewall (se algo deu errado)
sudo ufw disable

# O "Botão do Pânico" (apaga TODAS as regras e desabilita)
sudo ufw reset
```

---

## Autor do Artigo

* **Valdemir Bezerra de Souza Júnior**
* Analista Infraestrutura | Devops | SRE | Cloud | Oracle Cloud | Linux | Docker | Kubernets | Python | Go | Rust | Lua | N8N | No Code
* [Link para o Artigo Original](https://www.linkedin.com/pulse/para-al%C3%A9m-do-iptables-um-guia-pr%C3%A1tico-de-seguran%C3%A7a-1-valdemir-jhudf/?trackingId=PYbnZYC4Q8yfZIA5wpxmdA%3D%3D)
