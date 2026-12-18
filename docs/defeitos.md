# Defeitos provocados e diagnóstico

Depois de montar o laboratório, provoquei duas falhas de propósito para praticar o diagnóstico. Em cada uma, registrei o sintoma, a investigação, a causa e a solução.

## Método de investigação

Os testes foram feitos no cliente, do mais simples ao mais complexo. O ponto em que a sequência falha mostra onde procurar.

| Pergunta | Comando |
|---|---|
| Tenho IP? | `ip -br a` |
| Alcanço o roteador? | `ping -c 2 192.168.10.1` |
| Alcanço o servidor? | `ping -c 2 192.168.20.10` |
| O nome resolve? | `getent hosts servidor.lab.internal` |
| O site responde? | `wget -O- http://servidor.lab.internal` |

Antes de cada defeito, os testes passaram: o cliente tinha IP em `192.168.10.x`, alcançava o servidor e abria o site pelo nome.

---

## Defeito 1: o site não abre pelo nome

### Como foi provocado

No servidor:

```bash
sudo systemctl stop dnsmasq
```

### Sintoma

O cliente não conseguia abrir `http://servidor.lab.internal`.

### Investigação

| Teste | Resultado | O que indica |
|---|---|---|
| `ip -br a` | `192.168.10.187` | o cliente tem IP |
| `ping 192.168.20.10` | 0% de perda | rede e roteamento funcionam até o servidor |
| `getent hosts servidor.lab.internal` | sem resposta | o nome não foi traduzido |
| `wget -O- http://servidor.lab.internal` | `Temporary failure in name resolution` | falha na resolução de nomes |

O `ping` pelo IP funcionava e só a busca pelo nome falhava. Isso isola o problema no DNS, e não na rede.

No servidor, `systemctl status dnsmasq` mostrou `Active: inactive (dead)`, e os logs mostraram `Stopped dnsmasq.service`.

### Causa

O serviço `dnsmasq` do servidor, responsável pelo DNS, estava parado.

### Solução

```bash
sudo systemctl start dnsmasq
```

Depois, `getent hosts servidor.lab.internal` e `wget -qO- http://servidor.lab.internal` voltaram a funcionar.

### Aprendizado

Testar pelo IP e pelo nome separa falha de rede de falha de DNS.

---

## Defeito 2: o cliente fica sem IP

### Como foi provocado

No roteador:

```bash
sudo systemctl stop dnsmasq
```

No cliente, para pedir um IP novo:

```bash
sudo ifdown enp0s3
sudo ifup enp0s3
```

### Sintoma

O cliente ficou sem acesso ao roteador, ao servidor e à internet.

### Investigação

| Evidência | O que indica |
|---|---|
| `soliciting a DHCP lease` | o cliente pediu um IP |
| `using IPv4LL address 169.254.140.36` | ninguém respondeu, e o cliente se atribuiu um endereço de emergência |
| `ping 192.168.10.1` com 100% de perda | o roteador não é alcançado |
| `Destination Host Unreachable` | o cliente não tem rota válida |
| placa `UP` e `carrier acquired` | não é problema de cabo nem de placa |

Um endereço `169.254.x.x` indica que o pedido DHCP ficou sem resposta. O servidor DHCP estava funcionando, então a falha estava no caminho entre o cliente e ele. O pedido DHCP é um broadcast e não atravessa o roteador sozinho. Quem o repassa é o relay, que roda no roteador.

No roteador, `systemctl status dnsmasq` mostrou `Active: inactive (dead)`.

### Causa

O `dnsmasq` do roteador, que faz o relay DHCP, estava parado. O pedido do cliente morria no roteador e nunca chegava ao servidor.

### Solução

No roteador:

```bash
sudo systemctl start dnsmasq
```

No cliente:

```bash
sudo ifdown enp0s3
sudo ifup enp0s3
```

O cliente voltou a receber IP em `192.168.10.x` e a abrir o site.

### Aprendizado

O sintoma apareceu no cliente, mas a causa estava em outra máquina, no meio do caminho. Por isso é importante seguir a ordem dos testes e descobrir até onde o pacote chega.
