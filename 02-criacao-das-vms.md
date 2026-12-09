# 02 — Criação das VMs (Grupo 5)

## 1. Hardware de cada VM

| Item | Valor |
|:--|:--|
| Sistema | Ubuntu Server 22.04.5 LTS (`ubuntu-22.04.5-live-server-amd64.iso`) |
| CPU | 1 |
| RAM na instalação |  2048 MB |
| RAM após a instalação e a primeira atualização | 1024 MB |
| Disco | 25 GB, VDI, alocação dinâmica |
| Placa de rede na instalação | NAT |
| Pasta da ISO (Windows) | `C:\2026.2\BSI\VM\original` |
| Pasta das VMs (Windows) | `C:\2026.2\BSI\VM\grupo05` |

> **PC3 (g5-pc3-vm1 e g5-pc3-vm2, Thiago):** 1 CPU, RAM de 1536 MB na instalação e 512 MB depois da instalação, disco de 32 GB (VDI, alocação dinâmica), placa de rede em NAT. Pasta das VMs no Windows: `C:\2026.2\BSI\VM\thiagoluiz`.


## 2. VMs do grupo

| PC | VM no VirtualBox / hostname | Criada por |
|:--:|:--|:--|
| PC1 | g5-pc1-vm1 | Sarah Amorim dos Santos |
| PC1 | g5-pc1-vm2 | Sarah Amorim dos Santos |
| PC2 | g5-pc2-vm1 | Pedro Henrique Rocha Cavalcante |
| PC2 | g5-pc2-vm2 | Pedro Henrique Rocha Cavalcante |
| PC3 | g5-pc3-vm1 | Thiago Luiz da Silva |
| PC3 | g5-pc3-vm2 | Thiago Luiz da Silva |
| PC4 | g5-pc4-vm1 | Arlan Montilares de Oliveira da Slva |
| PC4 | g5-pc4-vm2 | Arlan Montilares de Oliveira da Slva |

## 3. Instalação do Ubuntu Server

Seguindo o Roteiro 01, com estes ajustes:

- Nome da VM no VirtualBox e **Your server's name** no instalador: o hostname curto (ex.: `g5-pc1-vm1`).
- Usuário administrador: `administrador`, com a senha padrão do laboratório.
- **Install OpenSSH Server** marcado.
- Placa de rede em **NAT** durante toda a instalação.

<!--![Configuração da VM no VirtualBox](imagens/g5-pc1-vm1_virtualbox_config.png)-->

<!--![Instalador com OpenSSH marcado](imagens/g5-pc1-vm1_instalador_openssh.png)-->

**Particionamento (PC3).** Foi usado o layout personalizado com LVM, conforme o Roteiro 01:

| Ponto de montagem | Volume | Tamanho | Formato |
|:--|:--|:--:|:--|
| `/boot` | partição | 1 GB | ext4 |
| `/` | `ubuntu-lv` (VG `ubuntu-vg`) | 29 GB | ext4 |
| swap | `swap-lv` (VG `ubuntu-vg`) | ~2 GB (1,996 GB) | swap |

O instalador também criou uma partição de 1 MB (*BIOS grub spacer*), necessária para o GRUB.

![Particionamento LVM da g5-pc3-vm1](imagens/pc3-vm1-lvm.png)

## 4. Atualização e utilitários (ainda em NAT)

```bash
sudo apt update
sudo apt install -y net-tools traceroute
```
Esse conjunto de comandos pertence ao gerenciador de pacotes APT (*Advanced Package Tool*) do Ubuntu Server. Ele primeiro atualiza a lista local de repositórios disponíveis e, em seguida, baixa e instala automaticamente os utilitários de rede clássicos (```ifconfig```, ```netstat```, ```route```) e o rastreador de rotas de pacotes (```traceroute```). No projeto, isso é essencial porque o Ubuntu Server moderno não traz essas ferramentas pré-instaladas, e o script oficial de validação exige esses pacotes para diagnosticar interfaces e mapear caminhos entre as 8 VMs.

```bash
# Validação
ifconfig --version && traceroute --version
```

Essa linha encadeia dois comandos de consulta de versão ligados pelo operador lógico ```&&```, que só executa o segundo comando se o primeiro funcionar sem erros. Eles consultam os binários recém-instalados (```ifconfig``` e ```traceroute```) para imprimir suas versões no terminal e confirmar que estão prontos para uso no sistema. No projeto, isso valida rapidamente a instalação antes de rodar o script oficial, garantindo que não haja falhas nas dependências de rede das máquinas virtuais.

Saída obtida:

![net-tools traceroute do pc1-vm1](imagens/pc1-vm1-traceroute.png)
- *g5-pc1-vm1*

![net-tools traceroute do pc1-vm2](imagens/p1-vm2-traceroute.png)
- *g5-pc1-vm2*

![net-tools traceroute do pc2-vm1](imagens/pc2-vm1-traceroute.png)
- *g5-pc2-vm1*

![net-tools traceroute do pc2-vm2](imagens/pc2-vm2-traceroute.png)
- *g5-pc2-vm2*

![net-tools traceroute do pc3-vm1](imagens/pc3-vm1-traceroute.png)
- *g5-pc3-vm1*

![net-tools traceroute do pc3-vm2](imagens/pc3-vm2-traceroute.png)
- *g5-pc3-vm2*

![net-tools traceroute do pc4-vm2](imagens/pc4-vm1_P03-utilitarios.png)
- *g5-pc4-vm1 e g5-pc4-vm2* (As VMs do pc4 são clones, então têm as mesmas configurações de utilitários de rede)

## 5. Script de validação

```bash
wget https://raw.githubusercontent.com/alaelson/fnrc_bsi_2026.2/main/projeto-final/validacao-pf.sh
ls -l validacao-pf.sh
```

Durante a prática no laboratório, todas as VMs passaram na validação. 

Saída obtida:

![Validação 1](imagens/pc1-vm1.png)
![Validação 2](imagens/pc1-vm2.png)
![Validação 3](imagens/pc2-vm2.png)
![Validação 4](imagens/validacao-pc4-vm2.jpg)

## 6. Redução de memória

Com a VM desligada, após a primeira atualização, a RAM foi reduzida de 1536 MB para 512 MB (Configurações → Sistema → Placa-Mãe → Memória Base).
