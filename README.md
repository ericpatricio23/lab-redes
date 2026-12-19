# Laboratório de redes Linux

Laboratório de redes montado em três máquinas virtuais, com um roteador Linux ligando duas redes, DHCP com relay, DNS próprio, servidor web e firewall.

O objetivo foi entender como cada peça funciona, e não só instalá-la. Por isso o projeto inclui o [registro de dois defeitos provocados e diagnosticados](docs/defeitos.md).

## Topologia

```mermaid
flowchart TB
    Internet((Internet))
    R["Roteador (Debian 13)<br/>NAT, firewall e DHCP relay"]
    C["Cliente (Debian 13)<br/>IP via DHCP"]
    S["Servidor (Ubuntu Server 26.04)<br/>DHCP, DNS e Nginx"]
    Internet <-->|"enp0s3 (NAT do VirtualBox)"| R
    R <-->|"enp0s9 · 192.168.10.1/24"| C
    R <-->|"enp0s8 · 192.168.20.1/24"| S
```

O servidor e o cliente ficam em redes diferentes. Toda a comunicação entre elas passa pelo roteador, que decide o que é permitido.

## Endereçamento

| Máquina | Rede | Interface | Endereço |
|---|---|---|---|
| Roteador | Internet (NAT) | `enp0s3` | DHCP do VirtualBox |
| Roteador | Servidores | `enp0s8` | `192.168.20.1/24` |
| Roteador | Clientes | `enp0s9` | `192.168.10.1/24` |
| Servidor | Servidores | `enp0s3` | `192.168.20.10/24` (fixo) |
| Cliente | Clientes | `enp0s3` | `192.168.10.100` a `192.168.10.200` (DHCP) |

As redes `servidores` e `clientes` são redes internas do VirtualBox. Elas não têm saída própria: só o roteador tem placa NAT.

## O que foi configurado

| Função | Máquina | Ferramenta |
|---|---|---|
| Roteamento | Roteador | `net.ipv4.ip_forward` (sysctl) |
| NAT | Roteador | `nftables` (`masquerade`) |
| Firewall | Roteador | `nftables` (política `drop` no `forward` e no `input`) |
| DHCP relay | Roteador | `dnsmasq` (`dhcp-relay`) |
| DHCP | Servidor | `dnsmasq` |
| DNS | Servidor | `dnsmasq` (`host-record` e encaminhamento ao `1.1.1.1`) |
| Site | Servidor | Nginx |

## Como o cliente recebe IP

O pedido DHCP do cliente é um broadcast e não atravessa roteadores. Por isso o roteador roda um relay:

1. O cliente envia o `DHCPDISCOVER` em broadcast na rede `192.168.10.0/24`.
2. O relay no roteador recebe o pedido e o repassa por unicast ao servidor, em `192.168.20.10`.
3. O servidor escolhe um endereço do intervalo `192.168.10.100` a `192.168.10.200` e responde.
4. O cliente recebe o IP, o gateway `192.168.10.1` e o DNS `192.168.20.10`.

## Firewall

A política padrão do encaminhamento entre redes é **descartar**. Só o que está na lista passa.

| Origem | Destino | Permitido |
|---|---|---|
| Servidor e clientes | Internet | tudo |
| Clientes | Servidor | DNS (UDP e TCP 53), DHCP (UDP 67), site (TCP 80) e ping |
| Clientes | Servidor | **SSH (TCP 22) bloqueado** |
| Respostas de conexões já permitidas | — | sim |

O que é bloqueado é registrado no log com o prefixo `BLOQUEADO:`.

### O que chega ao próprio roteador

A cadeia `input` também tem política **descartar**. Só entram o loopback, as respostas de conexões já iniciadas, o ping, o DHCP relay (UDP 67) e a renovação do IP da placa NAT. O SSH do roteador está fechado: ele é administrado pelo console do VirtualBox. Os bloqueios aparecem no log com o prefixo `BLOQUEADO-ROTEADOR:`.

Detalhes e validação em [docs/endurecimento-roteador.md](docs/endurecimento-roteador.md).

## Testes de validação

| Teste | Resultado esperado |
|---|---|
| Cliente recebe IP por DHCP | `192.168.10.x`, atravessando o relay |
| `ping servidor.lab.internal` | responde de `192.168.20.10` com `ttl=63` (um salto pelo roteador) |
| `wget -qO- http://servidor.lab.internal` | a página do Nginx |
| `ping ubuntu.com` | 0% de perda (NAT funcionando) |
| `ssh` do cliente ao servidor | `Connection timed out` |
| `ssh` do cliente ao roteador | `Connection timed out` |
| `journalctl -k \| grep BLOQUEADO` | linhas com `DPT=22` |
| Reiniciar as três VMs | tudo continua funcionando |

## Evidências

Capturas de tela do laboratório em funcionamento.

**Cliente: IP por DHCP, resolução de nomes, site e SSH bloqueado**

![Testes no cliente](docs/prints/cliente-testes.png)

**Roteador: regras do firewall e log dos pacotes bloqueados**

![Firewall e log no roteador](docs/prints/roteador-firewall-log.png)

**Servidor: Nginx ativo e respondendo**

![Nginx no servidor](docs/prints/servidor-nginx.png)

**Cliente: ping por IP, resolução do nome e página do site**

![DNS funcionando no cliente](docs/prints/cliente-dns-funcionando.png)

**Cliente: SSH ao roteador bloqueado, com o ping ainda respondendo**

![SSH ao roteador bloqueado](docs/prints/cliente-ssh-roteador-bloqueado.png)

**Roteador: regras da cadeia input e log do bloqueio**

![Cadeia input e log no roteador](docs/prints/roteador-input-log.png)

## Defeitos provocados

O [registro completo](docs/defeitos.md) mostra o sintoma, a investigação, a causa e a solução de cada um.

1. **DNS parado no servidor:** o `ping` pelo IP funcionava e só a resolução de nomes falhava.
2. **Relay parado no roteador:** o cliente ficou com um IP `169.254.x.x` porque o pedido DHCP não chegava ao servidor.

## Estrutura do repositório

```
configs/
├── roteador/
│   ├── interfaces        # placas de rede (/etc/network/interfaces)
│   ├── 99-roteador.conf  # encaminhamento de pacotes (/etc/sysctl.d/)
│   ├── nftables.conf     # NAT e firewall (/etc/nftables.conf)
│   └── relay.conf        # DHCP relay (/etc/dnsmasq.d/)
└── servidor/
    ├── 00-installer-config.yaml  # rede (/etc/netplan/)
    ├── lab.conf                  # DHCP e DNS (/etc/dnsmasq.d/)
    └── index.html                # página do site (/var/www/html/)
docs/
├── defeitos.md
├── endurecimento-roteador.md
└── prints/       # capturas de tela
```

## Ambiente

- VirtualBox em Windows 11
- Roteador e cliente: Debian 13 (sem interface gráfica)
- Servidor: Ubuntu Server 26.04 LTS
- Roteador com 3 placas de rede (1 NAT e 2 internas), servidor e cliente com 1 placa interna

## Observações e melhorias futuras

- O arquivo `00-installer-config.yaml` tem o `macaddress` da placa virtual deste laboratório. Em outra máquina, ele precisa ser trocado.
- O SSH do roteador está fechado e ele é administrado pelo console. Uma melhoria é liberar a porta 22 só para a rede de servidores, com login por chave.
- Automatizar a montagem com Ansible, para recriar o laboratório com um comando.
- Acrescentar monitoramento e backup da configuração.
