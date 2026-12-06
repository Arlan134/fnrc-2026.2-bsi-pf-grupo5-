# 06 — Testes e validação (Grupo 5)

## 1. Ping entre as VMs

Cada VM testa as outras 7 usando **IP**, **apelido** e **FQDN**. Exemplo manual:

```bash
ping -c 3 192.168.26.83
ping -c 3 g5-pc2-vm1
ping -c 3 g5-pc2-vm1.grupo5.bsi-26-2.maceio.lab
```

O comando `ping` envia pacotes ICMP ao destino para verificar se ele responde na rede, e a opção `-c 3` limita o teste a três pacotes em vez de rodar indefinidamente. Testar o mesmo destino por IP, apelido e FQDN mostra, de uma só vez, se a rede está funcionando e se a resolução de nomes está correta.

Para testar todas de uma vez, em cada VM (a tentativa para a própria VM pode ser ignorada):

```bash
for n in 81 82 83 84 85 86 87 88; do ping -c 3 192.168.26.$n; done

for h in g5-pc1-vm1 g5-pc1-vm2 g5-pc2-vm1 g5-pc2-vm2 g5-pc3-vm1 g5-pc3-vm2 g5-pc4-vm1 g5-pc4-vm2; do
  ping -c 3 "$h"
  ping -c 3 "$h.grupo5.bsi-26-2.maceio.lab"
done
```

O `for` repete o `ping` para cada item da lista: no primeiro laço, a variável `n` assume os finais de IP de 81 a 88, e no segundo, `h` percorre os apelidos das VMs, testando também o FQDN montado com `"$h.grupo5.bsi-26-2.maceio.lab"`. Assim você evita digitar 24 comandos à mão.

Saída obtida em g5-pc1-vm1:

<!--![Ping da g5-pc1-vm1 para as outras VMs](imagens/g5-pc1-vm1_ping.png)-->

Matriz de resultados:

| Origem \ Destino | pc1-vm1 | pc1-vm2 | pc2-vm1 | pc2-vm2 | pc3-vm1 | pc3-vm2 | pc4-vm1 | pc4-vm2 |
|:--|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| g5-pc1-vm1 | — | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| g5-pc1-vm2 | [ ] | — | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| g5-pc2-vm1 | [ ] | [ ] | — | [ ] | [ ] | [ ] | [ ] | [ ] |
| g5-pc2-vm2 | [ ] | [ ] | [ ] | — | [ ] | [ ] | [ ] | [ ] |
| g5-pc3-vm1 | [ ] | [ ] | [ ] | [ ] | — | [ ] | [ ] | [ ] |
| g5-pc3-vm2 | [ ] | [ ] | [ ] | [ ] | [ ] | — | [ ] | [ ] |
| g5-pc4-vm1 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | — | [ ] |
| g5-pc4-vm2 | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | — |

## 2. SSH entre VMs de PCs diferentes

Cada integrante acessa com o próprio usuário. Exemplo:

```bash
ssh sarah.santos@g5-pc3-vm2
hostname     # já dentro da sessão remota
w            # mostra a sessão aberta e o IP de origem
exit
```

O `ssh usuario@destino` abre uma sessão de terminal segura na outra VM usando o seu usuário, o que confirma que o serviço SSH e a autenticação estão funcionando entre PCs diferentes. Já dentro da sessão remota, `hostname` mostra o nome da máquina em que você realmente está, `w` lista quem está logado e de qual IP veio a conexão, e `exit` encerra a sessão e devolve você à VM de origem.

| Usuário | Origem | Destino | Resultado |
|:--|:--|:--|:--:|
| sarah.amorim | g5-pc1-vm1 | g5-pc3-vm2 | [ ] |
| pedro.rocha | <VM> | <VM de outro PC> | [ ] |
| thiago.luiz | <VM> | <VM de outro PC> | [ ] |
| arlan.montilares | <VM> | <VM de outro PC> | [ ] |

Saída obtida:

<!--![SSH da g5-pc1-vm1 para a g5-pc3-vm2](imagens/g5-pc1-vm1_ssh_g5-pc3-vm2.png)-->

## 3. Resolução de nomes

```bash
getent hosts g5-pc4-vm2
```

O `getent hosts` consulta o nome pelo mesmo caminho que o sistema usa de verdade (arquivo `/etc/hosts`, DNS etc.) e devolve o IP associado ao apelido. Se ele retornar o endereço esperado, a resolução de nomes está correta, sem depender de o `ping` ou o `ssh` estarem funcionando.

Saída obtida:

<!--![Resolução de nomes](imagens/g5-pc1-vm1_getent_hosts.png)-->

## 4. Script de validação

Em cada VM, editada a seção *CONFIGURAÇÃO DO GRUPO* do `validacao-pf.sh` (grupo = 5 e usuários do grupo) e executado:

```bash
sudo bash validacao-pf.sh | tee validacao-$(hostname -s).txt
```

O `sudo bash` executa o script com privilégios de administrador, necessários para verificar serviços e configurações do sistema. O `| tee` mostra a saída na tela e, ao mesmo tempo, grava uma cópia em arquivo, e o `$(hostname -s)` insere o nome curto da VM no nome do arquivo (por exemplo, `validacao-g5-pc1-vm1.txt`), deixando cada relatório identificado.

Resultado esperado: nenhum item com **FALHOU**:

| VM | Arquivo | Sem FALHOU |
|:--|:--|:--:|
| g5-pc1-vm1 | [validacao-g5-pc1-vm1.txt](validacao/validacao-g5-pc1-vm1.txt) | [ ] |
| g5-pc1-vm2 | [validacao-g5-pc1-vm2.txt](validacao/validacao-g5-pc1-vm2.txt) | [ ] |
| g5-pc2-vm1 | [validacao-g5-pc2-vm1.txt](validacao/validacao-g5-pc2-vm1.txt) | [ ] |
| g5-pc2-vm2 | [validacao-g5-pc2-vm2.txt](validacao/validacao-g5-pc2-vm2.txt) | [ ] |
| g5-pc3-vm1 | [validacao-g5-pc3-vm1.txt](validacao/validacao-g5-pc3-vm1.txt) | [ ] |
| g5-pc3-vm2 | [validacao-g5-pc3-vm2.txt](validacao/validacao-g5-pc3-vm2.txt) | [ ] |
| g5-pc4-vm1 | [validacao-g5-pc4-vm1.txt](validacao/validacao-g5-pc4-vm1.txt) | [ ] |
| g5-pc4-vm2 | [validacao-g5-pc4-vm2.txt](validacao/validacao-g5-pc4-vm2.txt) | [ ] |