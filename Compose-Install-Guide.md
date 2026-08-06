# Compose Install - Guide

## PREPARAÇÃO SERVIDOR

### Adicionar usuário systemhaus no sudoers

````
sudo visudo
systemhaus ALL=(ALL) NOPASSWD: ALL
````

### Verificar a distribuição LTS e atualizar o sistema

````
sudo apt update
sudo apt upgrade
reboot

sudo apt autoremove
reboot
````

### Verificar interface gráfica

````
type Xorg
````

### Verificar Roteamento

````
# Deve retornar 1
cat /proc/sys/net/ipv4/ip_forward  

# Se retornar 0
vim /etc/sysctl.conf
net.ipv4.ip_forward = 1
sysctl -p
reboot
````

### Configurar Swappiness e Cache Pressure

````
# Verificar valores atuais
cat /proc/sys/vm/swappiness
cat /proc/sys/vm/vfs_cache_pressure

# Reconfigurar valores se necessário
vim /etc/sysctl.conf
vm.swappiness = 10
vm.vfs_cache_pressure = 50
sysctl -p
reboot
````

### Habilitar HugePages

````
cat /proc/meminfo | grep Huge
vim /etc/sysctl.conf
vm.nr_hugepages = 2048
sysctl -p
reboot
````

### Verificar SHMAX

````
# Antes
sudo sysctl kernel.shmmax

# Calcular hugepagesize
# hugepagesize = (resultado do comando abaixo)
echo $[ $(getconf PAGESIZE) * $(grep HugePages_Total /proc/meminfo | awk '{print $2}') ]

# Reconfigurar pelo resultado
vim /etc/sysctl.conf
kernel.shmmax = 8388608
sysctl -p
reboot

# Depois
sudo sysctl kernel.shmmax
````

### Auditoria de tuning (alternativa aos passos manuais acima)

Os 4 passos manuais acima (swappiness, cache pressure, hugepages, shmmax) —
mais THP, que não tem seção própria aqui — podem ser auditados de uma vez
com o `antara-tuning-audit.sh` do submodule `infra/server-utils-scripts`
(ver "Instalação no Servidor do Cliente" mais abaixo). Ele sempre distingue runtime de arquivo
(o que realmente sobrevive a um reboot), então é mais confiável do que
conferir só o `cat /proc/sys/...` manualmente.

````
# Auditoria - não altera nada
sudo sh infra/server-utils-scripts/antara-tuning-audit.sh

# Aplica somente as correções necessárias
sudo sh infra/server-utils-scripts/antara-tuning-audit.sh --fix
````

### Desabilitar Firewall

````
ufw status
ufw disable
service firewalld status
service firewall status
reboot
````

### Adicionar SWAP

- Configurar swapfile com 2x o valor da memória RAM se for menor do que 16GB
- Configurar swapfile com 1x o valor da memória RAM se for igual ou maior do que 16GB

````
free -h
sudo fallocate -l 22G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
cp -rf /etc/fstab /etc/fstab_AAAAMMDD.bkp # se houver arquivo .bkp para deleção
vim /etc/fstab
/swapfile       none    swap    sw      0       0
````

### Instalar netcat, mutt, net-tools (ifconfig)

````
sudo apt install netcat-traditional
sudo apt install mutt
sudo apt install net-tools
````

### Instalar Chaves SSH

Abra o Git Deploy como antara-update e siga os passos de criação (RSA-2048):

````
ssh-keygen -t rsa -b 2048 -C "<comment>"
vi /root/.ssh/id_rsa.pub
````

### Definir ponto de montagem do Antara

O diretório normalmente é definido pelo cliente, caso contrário, é no /Antara.

Pasta: `/media/data/Antara`

````
df -kh
fdisk -l
````

### Configurações Globais do Git

````
git config --global user.email "antara@systemhaus.com.br"
git config --global user.name "Antara Update"
````

### Instalar Docker

Siga as instruções em https://docs.docker.com/engine/install/ubuntu/

---

## INSTALAÇÃO COMPOSE

### Criação do Repositório Cliente

- Criar projeto em http://deploy.systemhaus.com.br:6070/devops24/clientes. Manter o path minúsculo, conforme sugerido pelo GitLab.
  `New Project > Create blank project`
- Clonar o projeto recém criado localmente (VS Code). Seguir as instruções da página inicial do projeto.
- Clonar/Atualizar o projeto Template localmente (VS Code).
- Copiar os arquivos do Template para o projeto e comitar a cópia.
- Acessar o servidor e clonar o projeto do cliente dentro do diretório de instalação ("/Antara").
- Executar o **make-environment.sh**.
- Configurar os arquivos *config* (comparar arquivos *config* e de outro cliente), comitar e enviar para o servidor (git pull).

### Configuração TeamCity - Se Antara 5.7 (6.0 não usa TC)

*Usar o Pampa como referência? Talvez. Ele não tem o Build Create Custom Folder.* 

- Configurar Build Steps
  - Create Custom Folder  *(ainda não consegui consegui confirmar se realmente é necessário)*
  - Upload to Compose Environment (SSH Upload)
  - Build Docker Release in Compose Environment (SSH Exec)
- Configurar Parameters
  - system.antara-jnlp-codebase  *(não sei se precisa para ambientes internos, vou testar com o JBS Arg)*
  - reverse.dep.*.env.branchName
  - reverse.dep.*.env.JAVA_HOME
  - reverse.dep.AntaraConnect_Client.system.connect.config.dir
  - system.customer.dir
  - system.integration-framework.dir
  - system.integration-server.dir

### Instalação no Servidor do Cliente

- (Opcional, recomendado) Rodar `sudo sh infra/server-utils-scripts/antara-tuning-audit.sh --fix` para aplicar o tuning de kernel antes de subir os composes.
- Executar **run.sh** do compose `infra`.
- Executar **run.sh** do compose `common`.
- Executar o script de inicialização do banco do UpdateToolClient em $PWD/common/postgres-utils-scripts/**run_start_updatetoolclient.sh**.
- Executar **run.sh** do compose `common` novamente.
- Restaurar uma cópia do banco para os ambientes PTA e TTA.
- Subir ambiente `tta`.
- Subir ambiente `pta`.

---

Linux - Aumentar swapfile

WARNING: Your kernel does not support swap limit capabilities

Linux - Remover arquivo swap
