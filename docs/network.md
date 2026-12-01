# Network Configuration

## VirtualBox Network Adapters

| Adapter | Mode | Purpose |
|---|---|---|
| Adapter 1 | NAT | Internet access and package installation |
| Adapter 2 | Internal Network | Communication between mail servers |

## IP Addressing

| Server | IPv4 address |
|---|---|
| Headquarters | 10.10.10.10/24 |
| Branch | 10.10.10.20/24 |

Static IP addresses are configured using Netplan.

## Network Verification

```bash
ip -4 a
ip route
```

From headquarters:

```bash
ping -c 4 10.10.10.20
telnet 10.10.10.20 25
```

From branch:

```bash
ping -c 4 10.10.10.10
telnet 10.10.10.10 25
```

## Mail Routing

Messages addressed to the branch domain are forwarded by headquarters using Postfix transport maps.

Non-local messages originating from the branch are routed through headquarters using the relayhost parameter.

Direct IP-based routing eliminates the need for a dedicated DNS server in this laboratory environment.

## SSH Access

VirtualBox NAT port forwarding provides administrative access from the host machine.

| Server | Host port | Guest port |
|---|---|---|
| Headquarters | 2221 | 22 |
| Branch | 2222 | 22 |

```bash
ssh -p 2221 user@127.0.0.1
ssh -p 2222 user@127.0.0.1
```

The forwarded ports are bound to the host loopback address.
