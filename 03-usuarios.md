# 03 — Usuários (Grupo 5)

## 1. Usuários

Todas as 8 VMs têm o mesmo conjunto de usuários:

| Usuário | Quem é |
|:--|:--|
| administrador | Administrador (criado na instalação) |
| sarah.amorim | Sarah Amorim dos Santos |
| pedro.rocha | Pedro Henrique Cavalcante Rocha |
| arlan.montilares | Arlan Montilares de Oliveira Silva |
| thiago.luiz | Thiago Luiz da Silva |

Cada usuário tem diretório em `/home/<usuário>` e shell `/bin/bash`.

## 2. Criação (executada em cada VM)

```bash
for u in sarah.amorim pedro.rocha arlan.montilares thiago.luiz; do
  sudo useradd -m -s /bin/bash "$u"
  sudo passwd "$u"
done
```

Esse bloco é um laço de repetição for em Shell Script que automatiza a criação de contas de usuários no Linux. Ele percorre a lista com os nomes dos quatro integrantes, criando cada usuário com seu respectivo diretório pessoal (```-m```), definindo o interpretador padrão como ```/bin/bash``` (```-s```) e solicitando a definição da senha (```passwd```) para cada conta. No projeto, isso garante que todos os membros da equipe tenham acesso individual padronizado e autenticado via SSH nas oito máquinas virtuais, cumprindo um dos requisitos verificados pelo script de validação.

## 3. Verificação

```bash
ls -l /home
```

O comando ls -l /home é um utilitário nativo do Linux que lista o conteúdo de diretórios em formato detalhado (long listing). Ele exibe as pastas pessoais criadas dentro de /home, mostrando suas permissões, proprietários e grupos associados. No projeto, ele confirma visualmente se os diretórios pessoais dos quatro integrantes foram gerados corretamente e pertencem a cada respectivo usuário, atendendo aos critérios checados pelo script de validação.

Saída obtida:

![Usuários do pc1-vm1](imagens/pc1-vm1-usuarios.png)
- *g5-pc1-vm1*

![Usuários do pc1-vm2](imagens/pc1-vm2-usuarios.png)
- *g5-pc1-vm2*

![Usuários do pc2-vm1](imagens/pc2-vm1-usuarios.png)
- *g5-pc2-vm1*

![Usuários do pc2-vm2](imagens/pc2-vm2-usuarios.png)
- *g5-pc2-vm2*

![Usuários do pc3-vm1](imagens/pc3-vm1-usuarios.png)
- *g5-pc3-vm1*

![Usuários do pc3-vm2](imagens/pc3-vm2-usuarios.png)
- *g5-pc3-vm2*

![Usuários do pc4-vm1](imagens/pc4-vm1_P05-usuarios.png)
- *g5-pc4-vm1 e g5-pc4-vm2* (As VMs do pc4 são clones, então têm as mesmas configurações de usuários)


## 4. VMs onde foi feito

| VM | Feito por | Verificado |
|:--|:--|:--:|
| g5-pc1-vm1 | Sarah Amorim dos Santos | [x] |
| g5-pc1-vm2 | Sarah Amorim dos Santos | [x] |
| g5-pc2-vm1 | Pedro Henrique Cavalcante Rocha | [x] |
| g5-pc2-vm2 | Pedro Henrique Cavalcante Rocha | [x] |
| g5-pc3-vm1 | Thiago Luiz da Silva | [x] |
| g5-pc3-vm2 | Thiago Luiz da Silva | [x] |
| g5-pc4-vm1 | Arlan Montilares de Oliveira Silva | [x] |
| g5-pc4-vm2 | Arlan Montilares de Oliveira Silva | [x] |
