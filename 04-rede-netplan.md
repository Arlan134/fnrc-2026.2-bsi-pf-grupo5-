# 04 — Placa em Ponte e IP estático (Grupo 5)

## 1. Placa em Ponte no VirtualBox

Com a VM desligada: **Configurações → Rede → Adaptador 1 → Conectado a: Placa em Ponte**, selecionando a placa de rede física do PC.

<!--
![Bridge no PC1](imagens/pc1_virtualbox_bridge.png)

![Bridge no PC2](imagens/pc2_virtualbox_bridge.png)

![Bridge no PC3](imagens/pc3_virtualbox_bridge.png)

![Bridge no PC4](imagens/pc4_virtualbox_bridge.png)
-->

## 2. Netplan

Em cada VM:

```bash
ls /etc/netplan/
sudo nano /etc/netplan/00-installer-config.yaml   # nome do arquivo listado
```
Esses comandos acessam o gerenciador de configuração de rede Netplan do Ubuntu Server por meio de um editor de texto no terminal (```nano```). O ```ls``` lista os arquivos existentes no diretório ```/etc/netplan/``` para confirmar o nome exato da configuração ativa, enquanto o ```sudo nano``` abre esse arquivo YAML com privilégios de administrador para edição. No projeto, isso é fundamental porque permite substituir o IP dinâmico (DHCP) pelo IP estático exigido na sub-rede ```/28``` de cada VM.

A rede não tem gateway, então o arquivo não tem `routes` nem `nameservers`. Os arquivos de cada VM estão em [configs/netplan/](configs/netplan/).

| VM | IP / máscara | Arquivo |
|:--|:--|:--|
| g5-pc1-vm1 | 192.168.26.81/28 | [g5-pc1-vm1.yaml](configs/netplan/g5-pc1-vm1.yaml) |
| g5-pc1-vm2 | 192.168.26.82/28 | [g5-pc1-vm2.yaml](configs/netplan/g5-pc1-vm2.yaml) |
| g5-pc2-vm1 | 192.168.26.83/28 | [g5-pc2-vm1.yaml](configs/netplan/g5-pc2-vm1.yaml) |
| g5-pc2-vm2 | 192.168.26.84/28 | [g5-pc2-vm2.yaml](configs/netplan/g5-pc2-vm2.yaml) |
| g5-pc3-vm1 | 192.168.26.85/28 | [g5-pc3-vm1.yaml](configs/netplan/g5-pc3-vm1.yaml) |
| g5-pc3-vm2 | 192.168.26.86/28 | [g5-pc3-vm2.yaml](configs/netplan/g5-pc3-vm2.yaml) |
| g5-pc4-vm1 | 192.168.26.87/28 | [g5-pc4-vm1.yaml](configs/netplan/g5-pc4-vm1.yaml) |
| g5-pc4-vm2 | 192.168.26.88/28 | [g5-pc4-vm2.yaml](configs/netplan/g5-pc4-vm2.yaml) |

## 3. Aplicação e conferência

```bash
sudo netplan apply
ip -4 addr show enp0s3
ip route
```

Esse conjunto reúne comandos administrativos de aplicação e validação de rede no Linux. O ```sudo netplan apply``` lê o arquivo YAML e ativa as novas regras de rede, enquanto ```ip -4 addr show enp0s3``` exibe o endereço IPv4 atribuído à interface de rede e ```ip route``` lista a tabela de rotas ativas. No projeto, essa sequência confirma imediatamente se o IP estático ```/28``` e o isolamento da sub-rede local entraram em vigor sem erros de sintaxe ou rotas externas indesejadas.

```bash
sudo cat /etc/netplan/*.yaml
```

O comando ```sudo cat /etc/netplan/*.yaml``` combina o utilitário de leitura de arquivos ```cat``` com privilégios de administrador (```sudo```) e o ```*.yaml```. Ele imprime no terminal o conteúdo completo de todos os arquivos de configuração do Netplan armazenados dentro do diretório ```/etc/netplan/```. No projeto, ele é fundamental para auditar rapidamente a indentação, conferir se há apenas um arquivo ativo e garantir que o IP estático ```/28``` e o ```dhcp4: false``` estão gravados sem erros.

![IP da g5-pc1-vm1](imagens/pc1-vm1-netplan.png)
- *Saída obtida em g5-pc1-vm1*

![IP da g5-pc1-vm2](imagens/pc1-vm2-netplan.png)
- *Saída obtida em g5-pc1-vm2*

![IP da g5-pc2-vm1](imagens/pc2-vm1-netplan.png)
- *Saída obtida em g5-pc2-vm1*

![IP da g5-pc2-vm2](imagens/pc2-vm2-netplan.png)
- *Saída obtida em g5-pc2-vm2*

![IP da g5-pc3-vm1](imagens/pc3-vm1-netplan.png)
- *Saída obtida em g5-pc3-vm1*

![IP da g5-pc3-vm2](imagens/pc3-vm2-netplan.png)
- *Saída obtida em g5-pc3-vm2*


![IP da g5-pc4-vm1](imagens/pc4-vm1_P08-ip-estatico.png)
- *Saída obtida em g5-pc4-vm1*

![IP da g5-pc4-vm2](imagens/pc4-vm2_P08-ip-estatico.png)
- *Saída obtida em g5-pc4-vm2*
