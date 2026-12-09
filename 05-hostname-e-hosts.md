# 05 — Hostname e /etc/hosts (Grupo 5)

## 1. Hostname

Em cada VM, configurado o FQDN completo (exemplo na VM1 do PC1):

```bash
sudo hostnamectl set-hostname g5-pc1-vm1.grupo5.bsi-26-2.maceio.lab
hostname
cat /etc/hostname
```

Esse conjunto reúne comandos de configuração e verificação da identidade de rede no Linux. O ```sudo hostnamectl set-hostname``` define permanentemente o nome completo da máquina (FQDN), enquanto ```hostname``` e ```cat /etc/hostname``` consultam o nome ativo no sistema e o arquivo onde ele ficou gravado. No projeto, isso garante que cada VM seja identificada exatamente pelo domínio oficial exigido no laboratório e passe na verificação de identidade do script de validação.

| VM | FQDN configurado |
|:--|:--|
| g5-pc1-vm1 | g5-pc1-vm1.grupo5.bsi-26-2.maceio.lab |
| g5-pc1-vm2 | g5-pc1-vm2.grupo5.bsi-26-2.maceio.lab |
| g5-pc2-vm1 | g5-pc2-vm1.grupo5.bsi-26-2.maceio.lab |
| g5-pc2-vm2 | g5-pc2-vm2.grupo5.bsi-26-2.maceio.lab |
| g5-pc3-vm1 | g5-pc3-vm1.grupo5.bsi-26-2.maceio.lab |
| g5-pc3-vm2 | g5-pc3-vm2.grupo5.bsi-26-2.maceio.lab |
| g5-pc4-vm1 | g5-pc4-vm1.grupo5.bsi-26-2.maceio.lab |
| g5-pc4-vm2 | g5-pc4-vm2.grupo5.bsi-26-2.maceio.lab |


<!--![Hostname da g5-pc1-vm1](imagens/g5-pc1-vm1_hostname.png)-->

## 2. /etc/hosts

Como a rede não tem servidor DNS, a resolução é local.

```text
# Grupo 5 - bsi-26-2 - grupo5.bsi-26-2.maceio.lab
192.168.26.81    g5-pc1-vm1.grupo5.bsi-26-2.maceio.lab    g5-pc1-vm1
192.168.26.82    g5-pc1-vm2.grupo5.bsi-26-2.maceio.lab    g5-pc1-vm2
192.168.26.83    g5-pc2-vm1.grupo5.bsi-26-2.maceio.lab    g5-pc2-vm1
192.168.26.84    g5-pc2-vm2.grupo5.bsi-26-2.maceio.lab    g5-pc2-vm2
192.168.26.85    g5-pc3-vm1.grupo5.bsi-26-2.maceio.lab    g5-pc3-vm1
192.168.26.86    g5-pc3-vm2.grupo5.bsi-26-2.maceio.lab    g5-pc3-vm2
192.168.26.87    g5-pc4-vm1.grupo5.bsi-26-2.maceio.lab    g5-pc4-vm1
192.168.26.88    g5-pc4-vm2.grupo5.bsi-26-2.maceio.lab    g5-pc4-vm2
```

## 3. Linha 127.0.1.1

Em cada VM, a linha `127.0.1.1` aponta para o nome da própria máquina. Exemplo na g5-pc1-vm1:

```text
127.0.1.1    g5-pc1-vm1.grupo5.bsi-26-2.maceio.lab    g5-pc1-vm1
```

## 4. Conferência

```bash
cat /etc/hosts
```

O comando ```cat /etc/hosts``` é um utilitário nativo do Linux que lê e exibe no terminal o conteúdo completo do arquivo de resolução estática de nomes do sistema. Ele mostra a tabela local que associa endereços IP aos nomes de host e domínios configurados manualmente. No projeto, ele serve para conferir se os IPs ```/28``` e os FQDNs das 8 VMs (além da linha ```127.0.1.1``` da própria máquina) estão corretos, garantindo a comunicação por nome sem servidor DNS.

Saída obtida:

![/etc/hosts da g5-pc1-vm1](imagens/pc1-vm1-hosts.png)
- *g5-pc1-vm1*

![/etc/hosts da g5-pc1-vm2](imagens/pc1-vm2-hosts.png)
- *g5-pc1-vm2*

![/etc/hosts da g5-pc2-vm1](imagens/pc2-vm1-hosts.png)
- *g5-pc2-vm1*

![/etc/hosts da g5-pc2-vm2](imagens/pc2-vm2-hosts.png)
- *g5-pc2-vm2*

![/etc/hosts da g5-pc3-vm1](imagens/pc3-vm1-hosts.png)
- *g5-pc3-vm1*

![/etc/hosts da g5-pc3-vm2](imagens/pc3-vm2-hosts.png)
- *g5-pc3-vm2*

![/etc/hosts da g5-pc4-vm1](imagens/pc4-vm1_P11-hosts.png)
- *g5-pc4-vm1*

![/etc/hosts da g5-pc4-vm2](imagens/pc4-vm2_P09-hostname.png)
- *g5-pc4-vm2*
