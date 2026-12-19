# Fechando a cadeia `input` do roteador

## Contexto

O firewall do roteador tem duas cadeias que importam:

- `forward` decide o que **atravessa** o roteador entre as redes. Ela já tinha política `drop`.
- `input` decide o que **chega ao próprio roteador**. Ela só tinha o `type filter hook input`, sem política e sem regras, então tudo era aceito.

## O problema

Listando o que o roteador mantém em escuta (`sudo ss -tulnp`):

| Porta | Uso | Precisa ficar aberta? |
|---|---|---|
| UDP 67 | Relay DHCP (`dnsmasq`) | Sim |
| UDP 68 e UDP 546 | Cliente DHCP da placa NAT (`enp0s3`) | Sim, as respostas voltam por elas |
| TCP 22 (IPv4 e IPv6) | SSH do roteador | Não |

Com a cadeia `input` aberta, o SSH do roteador aceitaria conexões vindas das duas redes internas. O firewall protegia o que passava **por** ele, mas não o que chegava **nele**.

Não fiz um teste de conexão antes da mudança. A evidência do estado anterior é a cadeia sem política e a porta 22 em escuta.

## A mudança

Antes de alterar, guardei uma cópia do arquivo (`/etc/nftables.conf.bak`), para poder voltar atrás pelo console se algo desse errado. A cadeia passou a ter política `drop` e uma lista curta de liberações:

| Regra | Para quê |
|---|---|
| `policy drop;` | Tudo que não for liberado abaixo é descartado |
| `iifname "lo" accept` | O roteador conversa consigo mesmo |
| `ct state established,related accept` | Respostas a conexões que o próprio roteador iniciou |
| `ct state invalid drop` | Descarta pacotes sem sentido para o rastreamento de conexões |
| `icmp type echo-request accept` | Ping no roteador |
| `meta l4proto ipv6-icmp accept` | O IPv6 depende do ICMPv6 para descobrir vizinhos |
| `iifname { "enp0s8", "enp0s9" } udp dport 67 accept` | **Relay DHCP**: sem esta regra os clientes ficam sem IP |
| `iifname "enp0s3" udp sport 67 udp dport 68 accept` | Renovação do IP da placa NAT |
| `log prefix "BLOQUEADO-ROTEADOR: " counter` | Registra tudo que foi bloqueado |

O arquivo completo está em [`configs/roteador/nftables.conf`](../configs/roteador/nftables.conf).

Método:

1. Validar a sintaxe sem aplicar: `sudo nft -c -f /etc/nftables.conf`
2. Aplicar: `sudo systemctl restart nftables`
3. Conferir as regras carregadas: `sudo nft list chain inet filter input`

## Decisão: SSH fechado

O SSH do roteador ficou **fechado para todas as redes**. O roteador é administrado pelo console do VirtualBox. Uma alternativa seria liberar a porta 22 só para a rede de servidores, com login por chave, mas isso é uma mudança à parte e fica como melhoria futura.

## Validação

Depois de aplicar, o cliente foi ligado **depois** das novas regras, para provar que o DHCP continuava passando pelo relay.

| Teste | Resultado |
|---|---|
| Cliente recebe IP por DHCP | `192.168.10.187`, o relay passa pela regra da porta 67 |
| `ping 192.168.10.1` (do cliente) | Responde, `ttl=64` (sem salto no meio) |
| `ssh eric@192.168.10.1` (do cliente) | `Connection timed out` |
| `ping ubuntu.com` (do cliente) | 0% de perda, NAT e `forward` intactos |
| `wget http://servidor.lab.internal` (do cliente) | A página do site |
| `ping ubuntu.com` (do roteador) | 0% de perda, a regra `established,related` deixa a resposta voltar |
| Log no roteador | Tentativas na porta 22 registradas como `BLOQUEADO-ROTEADOR:` |

![Cliente: SSH ao roteador bloqueado](prints/cliente-ssh-roteador-bloqueado.png)

![Roteador: regras carregadas e log do bloqueio](prints/roteador-input-log.png)

## O que isso mostra

- No log do `forward`, os pacotes bloqueados tinham `OUT=enp0s8`, porque iam atravessar o roteador. Aqui o campo `OUT=` está **vazio**, porque o destino é o próprio roteador. Essa é a diferença entre as duas cadeias.
- O ping do cliente ao roteador tem `ttl=64`, e o ping ao servidor tem `ttl=63`. A diferença é o salto pelo roteador.
- Fechar uma porta é fácil. A parte delicada é não derrubar o que precisa funcionar, e por isso o teste do DHCP depois da mudança importa tanto quanto o do SSH.
